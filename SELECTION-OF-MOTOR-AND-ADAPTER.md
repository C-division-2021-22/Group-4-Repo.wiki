# MOTOR SELECTION :

## MASS CALCULATION :
 
### 1.Mass of X-axis Supporter(Mx)
        Volume of X-axis Supporter = length * breadth * height 
                                   = 8cm * 6cm * 2cm
                                   = 96 cm3
               Volume of two holes = 2(3.14 * (0.5 cm)2 * 6cm)
                                   = 2(4.71 cm3)
                                   = 9.42 cm3
         Actual volume of two X-axis Supporter = 2(96 cm3 -9.42 cm3)
                                               = 2(86.58 cm3)
                                               = 173.16 cm3
         Density of wood = 0.8 g/cm3
         Mass of X-axis Supporter = Volume of two X-axis Supporter * Density
                                  = 173.16 * 0.8
                                  = 138.528 g
  ### 2.Mass of rods 
       Length of rod = 40 cm
       Radius of hole = 0.5 cm
       Volume of two rods = 2(3.14 * (0.5)2 * 40)
                          = 2(31.4 cm3)
                          = 62.8 cm3
       Density of rod = 8 g/cm3
       Mass of rods = 62.8 * 8
                    = 502.4 g
   ### 3.Mass of linear bearings
       Mass of linear four bearings = 4(50) g
                                    = 200 g
    
### 4.Mass of servo motor = 9 g
    
### 5.Mass of pen = 1.5 g
  
 ###  6.Mass of penholder :
          Volume of penholder = length * breadth * height 
                       = 8cm * 5.5cm * 0.8cm
                       =35.2 g
           Density of wood = 0.8 g/cm3
           Mass of penholder = Volume of penholder * Density
                             = 35.2 * 0.8
                             = 28.16 g
   ###  7.Mass of belt = 10 g
   ###  8.Mass of extra materials = 100 g
       Total load (L) = Mass of X-axis supporter + Mass of rods + Mass of linear bearings + Mass of servo motor + Mass of pen + Mass of penholder + Mass 
                        of belt + Mass of extra materials
                       = 138.98 + 502.4 + 200 + 9 + 1.5 + 28.16 + 10 +100
                       = 989.588 g
                       = 0.989 kg
      Total load on two motors = 0.989 kg
      Total load on one motor =0.494 kg

## FORCE CALCULATION :  
      Coefficient of friction between plywood and mild steel = 0.1
      FORCE =   * Total load on one motor
          F =  0.1 * 0.494
            = 0.0494 kg

## TORQUE CALCULATION :                         
      Torque = Force * perpendicular distance * Factor of safety
             = 0.0494 * 0.75 * 2
             = 0.0741 kg-cm
       Therefore we decided to choose stepper motor.

# ADAPTER SELECTION :
 | Sl.No.| Component | Quantity | Voltage (V) | Current (mA) | Current Calculation |
 |-------|-----------|----------|-------------|--------------|---------------------|
 |  1    |  Arduino   |  1       |    5        |     250      | (1x250x1.5)= 375 mA |          
 |  2    |  Servo Motor| 1| 5 | 3x10^-3 |(1x3x10^-3x1.5) = 4.5 x 10^-3 mA| 
 |  3    |  Stepper Motor| 2| 5x2 =10 | 240x2=480 |(480x1x1.5) = 720 mA| 
 |||||Total Current |1095 mA |
 
## Required power adapter is : 1095mA @ 20V
