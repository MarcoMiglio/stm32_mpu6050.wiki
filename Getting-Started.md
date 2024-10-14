This page describes the setup procedure using CubeIDE.
Make sure to download the mpu6050.c and mpu6050.h files used to interact with the external IMU.  
The subsequent procedure describes the general setup used to run the code proposed in the main.c file, which implements all the available features available with this mpu6050 driver.

# I2C interface

Select "Connectivity -> I2C1". Enable the I2C line in fast mode (400 kHz).

<img width="560" alt="i2c_config" src="https://github.com/user-attachments/assets/c77ad275-d56f-4b26-bf14-051cc9640879">

In the same window select "DMA Settings" and enable the DMA channel as follows.

<img width="560" alt="i2c_dma" src="https://github.com/user-attachments/assets/6efea379-66d0-4ca5-9556-1db9e5147316">

Select "NVIC Settings" and make sure to enable the event interrupt. This is necessary to enter the callback once the trigger has been generated.

<img width="560" alt="i2c_nvic" src="https://github.com/user-attachments/assets/e9594469-66dc-4912-bed3-7c1a619602cf">

# GPIO pins

In the Pinout view window, enable PA9 as "GPIO_EXTI9". This pin is used to receive the zero motion interrupt signal while the MCU is in STOP MODE 2. In the same window select PC5 and click on "SYS_WKUP5", which will allow to wake up on motion events once the device has entered standby mode.

Select "System Core -> GPIO" and use this configuration for the PA9 pin in order to enable the internal pull-down resistor.

<img width="560" alt="exti_pin_cfg" src="https://github.com/user-attachments/assets/96749ecf-4958-424f-897c-34cdccc2e20b">

Click now on "NVIC Settings" and enable the EXTI line[9:5].

<img width="560" alt="exti_pin_nvic" src="https://github.com/user-attachments/assets/0ac7a599-fd89-431b-8c37-a46093992602">

# Internal RTC

The RTC is used both to generate an alarm signal as well as to keep the time reference to generate timestamps.  

Click on "Timers -> RTC" and select activate calendar (point 1). Enable internal WakeUp (Point 2) and activate NVIC interrupt line in the "NVIC Settings" window. Make sure to enable LSE in the clock configuration window, as LSE will be powered even during low power operation.

<img width="562" alt="rtc_cfg" src="https://github.com/user-attachments/assets/7261ce50-4742-4d9f-b393-9046ea1a4238">

