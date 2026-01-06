# INAV CLI Cheat Sheet (Servos)

Use these commands in the CLI tab for advanced servo configuration. 
**Note:** For Receiver and Radio setup, please use the **Receiver** tab in the GUI to avoid command errors.

## Servo Mixing (SMIX)
Use `smix` to map a radio channel (Source) to a physical Servo output.

```
# Syntax: smix <rule> <servo_index> <source_id> <rate> <speed> 
# servo_index: 0 to 15 (Servos S1, S2, etc.)
# source_id: 
#   0=Roll, 1=Pitch, 2=Yaw, 3=Throttle, 
#   4=RC5, 5=RC6, 6=RC7, 7=RC8 (Aux channels)

# Example: Mix RC Channel 6 (Aux 2) to Servo 3 (S3) at 100% rate
smix 0 3 5 100 0

# Save changes
save
```

## Reversing a Servo
To reverse a servo, change its weight to -100 in the mixer or use the parameters:
```
# Example: Reverse Servo 3 rule
smix 0 3 5 -100 0
save
```
