TODO: Description

```c
uint8_t bcl = min(127, surface_get(SURFACE_CL)/8);
uint8_t bl  = min(127, surface_get(SURFACE_L) /8);
uint8_t bc  = min(127, surface_get(SURFACE_C) /8);
uint8_t br  = min(127, surface_get(SURFACE_R) /8);
uint8_t bcr = min(127, surface_get(SURFACE_CR)/8);
```

## Line center

![line_center](./src/draw.io/export/line_center.png)

## Line left

![line_left](./src/draw.io/export/line_left.png)

## Line right

![line_right](./src/draw.io/export/line_right.png)
