# Troubleshooting Octane + Swoole

## Common Issues

### 1. Authentication State Leaking Between Requests

**Symptom:** User A sees User B's data.

```php
// CAUSE: Auth guard stored as singleton
// FIX: Flush auth between requests in config/octane.php
'flush' => [
    \Illuminate\Auth\AuthManager::class,
],

// Or reset manually
$this->app['events']->listen(RequestReceived::class, function ($event) {
    $event->app['auth']->forgetGuards();
});
```

### 2. Request Object Contamination

**Symptom:** Previous request's input data bleeds into current request.

```php
// This is handled automatically by Octane, but custom services
// that cache the Request object will break:

// BAD
class MyService
{
    public function __construct(private Request $request) {} // Stale!
}

// GOOD — resolve fresh each time
class MyService
{
    public function handle(): void
    {
        $request = app('request'); // Fresh per request
    }
}
```

### 3. File Uploads Failing

**Symptom:** Uploaded files are empty, missing, or corrupt.

```php
// Increase Swoole upload limits in config/octane.php
'swoole' => [
    'options' => [
        'upload_max_filesize' => 50 * 1024 * 1024, // 50MB
        'package_max_length' => 50 * 1024 * 1024,
    ],
],
```

### 4. Session Issues

**Symptom:** Sessions not persisting, CSRF token mismatches.

```php
// Ensure session driver supports concurrent access
// Use Redis or database driver, NOT file driver with Octane

// .env
SESSION_DRIVER=redis
```

### 5. Carbon/Date Caching

**Symptom:** `now()` returns stale timestamps.

```php
// Carbon::now() works correctly in Octane (re-evaluates each call)
// But cached date values don't:

// BAD
class Service
{
    private Carbon $startedAt;

    public function __construct()
    {
        $this->startedAt = now(); // Set once at worker boot!
    }
}

// GOOD
class Service
{
    public function getStartedAt(): Carbon
    {
        return now(); // Fresh each call
    }
}
```

### 6. Third-Party Package Incompatibility

**Symptom:** Random errors after multiple requests, memory growth.

```php
// Many packages use static state. Common offenders:
// - PDF generators (DomPDF, SnappyPDF) — use process isolation
// - Image manipulation (Intervention Image) — flush after use
// - Debugbar — disable in Octane

// Test pattern: make 100+ sequential requests and check for:
// 1. Memory growth
// 2. State leakage
// 3. Unexpected errors after N requests
```

### 7. Queue Workers vs Octane Workers

**Symptom:** Confusion about which handles what.

```
Octane workers → HTTP requests (web traffic)
Queue workers  → Background jobs (still run via php artisan queue:work)
Task workers   → Octane::concurrently() tasks

They are separate processes. Queue workers are NOT Octane workers.
Run both via Supervisor.
```

### 8. WebSocket/Reverb + Octane

**Symptom:** WebSocket connections dropping.

```
Reverb runs as a separate process, NOT inside Octane.
Octane handles HTTP. Reverb handles WebSockets.
Both can run on the same server with different ports.
```

## Debugging Commands

```bash
# Check if Octane is running
php artisan octane:status

# View worker PIDs and memory
ps aux | grep swoole

# Watch memory usage in real-time
watch -n 1 'ps -o pid,rss,command -p $(pgrep -f swoole) | awk "{print \$1, \$2/1024\"MB\", \$3}"'

# Reload after code changes
php artisan octane:reload

# Full restart (drops connections — use only when necessary)
php artisan octane:stop && php artisan octane:start --host=0.0.0.0 --port=8000
```
