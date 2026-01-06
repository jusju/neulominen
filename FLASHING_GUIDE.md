# How to Flash INAV Firmware (Stable 8.0.1)

This guide explains how to flash the **Stable 8.0.1** custom build (`inav_8.0.1_MATEKF405SE.hex`) to your Matek F405 Wing V2.

## IMPORTANT NOTE
**Use this 8.0.1 version.**
The previous error "You need to upgrade your firmware" appeared because the previous build was a development version (9.0.0) which was too new for your Configurator. This 8.0.1 build is the latest STABLE release and should work perfectly.

## Files
- **Firmware File**: `build/inav_8.0.1_MATEKF405SE.hex`

## Flashing Steps

### 1. Enter Firmware Flasher
1.  Open **INAV Configurator**.
2.  Click the **Firmware Flasher** tab on the left.

### 2. DFU Mode
1.  Hold the **Boot button** on the FC.
2.  Plug in USB.
3.  Ensure **DFU** appears in the top-right.

### 3. Load & Flash
1.  Click **"Load Firmware [Local]"**.
2.  Select: `build/inav_8.0.1_MATEKF405SE.hex`.
3.  Enable **"Full Chip Erase"**.
4.  Click **"Flash Firmware"**.

### 4. configuration
1.  Connect to the board.
2.  **Apply Custom Defaults** when prompted.
3.  Go to the **Receiver** tab. It should already be set to **CRSF** (ELRS) thanks to our pre-configuration.
    *   *If not, simply select "Serial Receiver" and "CRSF" in the dropdowns and click "Save and Reboot".*
