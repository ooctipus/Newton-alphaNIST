Add per-view pixel masks to `SensorCamera.update` to clear hidden pixels without tracing their rays, including during CUDA graph replay.
