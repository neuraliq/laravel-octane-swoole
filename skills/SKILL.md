---
name: laravel-octane-swoole
description: Laravel Octane with Swoole high-performance server patterns. Use when configuring Octane, optimizing Swoole workers, preventing memory leaks, handling concurrent tasks, or troubleshooting Octane issues in production.
compatible_agents:
  - Claude Code
  - Cursor
  - Windsurf
  - Copilot
tags:
  - laravel
  - octane
  - swoole
  - performance
  - concurrency
  - high-performance
  - server
---

# Laravel Octane with Swoole

Octane supercharges Laravel by serving applications via long-lived Swoole workers. The application boots once, stays in memory, and handles thousands of requests per second. This changes fundamental assumptions about how Laravel works.

## Context

You are optimizing Laravel for high-concurrency production workloads. This skill covers Octane installation, memory leak prevention, concurrent task execution, and production deployment patterns.

## Rules

1. Always use `$this->app->scoped()` instead of `$this->app->singleton()` for request-dependent services
2. Never mutate static properties unless you reset them — register a `RequestTerminated` listener
3. Never mutate `config()` at runtime — it persists across requests
4. Always set `max_requests` (default 500) to recycle workers and prevent slow memory leaks
5. Always use `Octane::concurrently()` for parallel I/O operations — uses Swoole task workers
6. Always test with Octane locally before deploying — state leakage bugs only appear under Octane
7. Use Octane tables for shared in-memory state across workers (rate limiting, counters)
8. Use `php artisan octane:reload` for zero-downtime deploys — never restart the whole process
9. Never use `dd()`, `die()`, or `exit()` in Octane — they kill the entire worker process
10. Always monitor worker memory via `octane:status` — set alerts for memory growth

## Examples

### Installation

```bash
composer require laravel/octane
php artisan octane:install --server=swoole

# Requires Swoole PHP extension
pecl install swoole
```

### Configuration

```php
// config/octane.php
return [
    'server' => 'swoole',
    'host' => '0.0.0.0',
    'port' => 8000,
    'workers' => env('OCTANE_WORKERS', 'auto'),
    'task_workers' => env('OCTANE_TASK_WORKERS', 'auto'),
    'max_requests' => env('OCTANE_MAX_REQUESTS', 500),

    'swoole' => [
        'options' => [
            'log_file' => storage_path('logs/swoole_http.log'),
            'log_level' => SWOOLE_LOG_WARNING,
            'package_max_length' => 10 * 1024 * 1024,
        ],
    ],
];
```

### Running Octane

```bash
# Development with file watching
php artisan octane:start --watch

# Production
php artisan octane:start --workers=4

# Zero-downtime reload
php artisan octane:reload

# Check status
php artisan octane:status
```

### Memory Leak Prevention

```php
// DANGEROUS — static properties accumulate across requests
class RequestLogger
{
    protected static array $logs = [];
    public function log(string $message) { static::$logs[] = $message; }
}

// SAFE — use request-scoped binding
class RequestLogger
{
    protected array $logs = [];
    public function log(string $message) { $this->logs[] = $message; }
}

$this->app->scoped(RequestLogger::class);

// DANGEROUS — singleton retains state
$this->app->singleton(Cart::class);

// SAFE — scoped is recreated each request
$this->app->scoped(Cart::class);
```

### Warm & Flush Services

```php
// config/octane.php
'warm' => [
    \App\Services\SearchService::class,
    \App\Services\CacheWarmer::class,
],

'flush' => [
    \App\Services\Cart::class,
    \App\Services\TenantContext::class,
],
```

### Concurrent Tasks

```php
use Laravel\Octane\Facades\Octane;

// Run tasks in parallel
[$users, $orders, $stats] = Octane::concurrently([
    fn () => User::where('active', true)->count(),
    fn () => Order::where('created_at', '>', now()->subDay())->sum('total'),
    fn () => Cache::remember('stats', 300, fn () => computeStats()),
]);

// With timeout (milliseconds)
[$result1, $result2] = Octane::concurrently([
    fn () => Http::timeout(5)->get('https://api.example.com/data'),
    fn () => DB::table('reports')->where('date', today())->first(),
], 10000);
```

### Ticks & Intervals

```php
use Laravel\Octane\Facades\Octane;

// Periodic background tasks
Octane::tick('metrics-flush', fn () => app(MetricsBuffer::class)->flush())
    ->seconds(10);

Octane::tick('health-check', fn () => pingExternalServices())
    ->seconds(60);
```

### Swoole Tables (Cross-Worker State)

Define tables in your Octane config — they are shared across all workers:

```php
// config/octane.php
'tables' => [
    // Format: 'name:rows' => ['column' => 'type']
    'rate_limits:1000' => [
        'attempts' => 'int',
        'last_attempt' => 'int',
    ],
],
```

Access tables from anywhere in your application:

```php
use Laravel\Octane\Facades\Octane;

// Write to table
Octane::table('rate_limits')->set('user:1', [
    'attempts' => 5,
    'last_attempt' => time(),
]);

// Read from table
$record = Octane::table('rate_limits')->get('user:1');
```

## Anti-Patterns

- Using singletons for request-scoped data — causes state leakage
- Mutating static arrays — memory grows indefinitely
- Modifying config at runtime — affects all subsequent requests
- Not setting `max_requests` — slow memory leaks accumulate
- Using `dd()` in production code — crashes worker processes
- Running without recycling — eventual OOM crashes

## References

- [Laravel Octane](https://laravel.com/docs/octane)
- [Swoole Documentation](https://www.swoole.co.uk/)
- [Octane Performance Tips](https://laravel.com/docs/octane#performance-tips)

## When to Use This Skill

Use this skill when:
- Configuring Octane for production
- Optimizing Swoole workers
- Preventing memory leaks in long-lived processes
- Handling concurrent tasks
- Troubleshooting Octane issues
- Setting up production deployment
