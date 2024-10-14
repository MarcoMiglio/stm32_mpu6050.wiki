This page lists the necessary informations to explain the working logic of the proposed setup.

# MPU6050 features

### Motion Interrupt
During motion interrupt the MPU6050 ticks the accelerometer axes at a configurable frequency (down to 1.25 Hz) while keeping all the other components into a low power state, reducing the necessary current to ~10 uA (plus 70-80 uA required by the voltage regulator).  
The correct procedure to setup the motion interrupt is implemented by the corresponding function located in the source file Core/Src/mpu6050.c
```
void MPU6050_setupZeroMotionInt(I2C_HandleTypeDef *I2Cx, uint8_t duration, uint8_t threshold, int16_t* offsets)
```

### Zero Motion Interrupt


### Internal FIFO buffer
