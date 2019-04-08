# Supported stepper motor drivers
The following list provides an overview of stepper drivers that have been tested to work with the ESP Stepper Motor Server.
Any driver not listed here has not been tested, this does not mean that it won't work. In general every stepper driver that has a step and direction input should be working.

Make sure to always adjust the motor current and the step size (microstepping) on the driver, before connecting it to the ESP. In general this can be done using dip switches or a potentiometer on the driver board itself.

* Pololu's DRV8825 Stepper Motor Driver Carrier: https://www.pololu.com/product/2133
* Pololu's A4988 Stepper Motor Driver Carrier: https://www.pololu.com/product/2980
* Sparkfun's Big Easy Driver: https://www.sparkfun.com/products/12859
* GeckoDrive G203V industrial controller: https://www.geckodrive.com/g203v.html