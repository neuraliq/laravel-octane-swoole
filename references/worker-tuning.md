# Worker Tuning & Memory Monitoring

## Worker Count Formula

**General rule:** workers = CPU cores × 2 (for I/O-bound apps) or CPU cores (for CPU-bound).

```php
// config/octane.php
'workers' => env('OCTANE_WORKERS', 'auto'),
// 'auto' = number of CPU cores

'task_workers' => env('OCTANE_TASK_WORKERS', 'auto'),
// 'auto' = number of CPU cores
```

### Sizing Guide

| Server Spec | Workers | Task Workers | Max Requests |
|-------------|---------|-------------|--------------|
| 1 vCPU, 1GB RAM | 2 | 1 | 250 |
| 2 vCPU, 4GB RAM | 4 | 2 | 500 |
| 4 vCPU, 8GB RAM | 8 | 4 | 500 |
| 8 vCPU, 16GB RAM | 16 | 8 | 1000 |

### max_requests

Workers restart after handling `max_requests` to prevent gradual memory leaks. Lower = more aggressive recycling.

```php
'max_requests' => env('OCTANE_MAX_REQUESTS', 500),
```

- **500** — Good default. Balances memory safety with performance.
- **250** — Use if you suspect slow memory leaks or work with large file uploads.
- **1000** — Only if your app is well-tested and memory-stable.
- **0** — Never recycle (dangerous, only for debugging).

## Memory Monitoring

### Custom Middleware

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

class OctaneMemoryMonitor
{
    public function handle(Request $request, Closure $next)
    {
        $response = $next($request);

        $memoryMB = round(memory_get_usage(true) / 1024 / 1024, 2);
        $peakMB = round(memory_get_peak_usage(true) / 1024 / 1024, 2);

        if ($memoryMB > 128) {
            Log::warning('High worker memory', [
                'memory_mb' => $memoryMB,
                'peak_mb' => $peakMB,
                'uri' => $request->getRequestUri(),
                'method' => $request->method(),
                'worker_pid' => getmypid(),
            ]);
        }

        return $response;
    }
}
```

### Prometheus Metrics (Tick-based)

```php
use Laravel\Octane\Facades\Octane;

Octane::tick('worker-metrics', function () {
    $metrics = [
        'worker_pid' => getmypid(),
        'memory_usage_mb' => round(memory_get_usage(true) / 1024 / 1024, 2),
        'peak_memory_mb' => round(memory_get_peak_usage(true) / 1024 / 1024, 2),
        'timestamp' => now()->toIso8601String(),
    ];

    // Push to your metrics system
    Cache::put("octane:metrics:" . getmypid(), $metrics, 30);
})->seconds(15);
```

## Load Testing

```bash
# Install wrk for benchmarking
# Test with your actual production worker count
wrk -t4 -c100 -d30s http://localhost:8000/api/health

# Compare: php artisan serve (FPM mode)
wrk -t4 -c100 -d30s http://localhost:8000/api/health

# Expected improvement: 3-10x throughput depending on workload
```

### What to Watch During Load Tests

1. **Memory per worker** — Should plateau, not continuously grow
2. **Response time P99** — Under load, P99 should stay acceptable
3. **Worker restarts** — Frequent restarts from max_requests = potential leak
4. **Error rate** — Any 500s likely indicate state contamination
