# ESP32 Spectrum Analyzer

Desktop spectrum analyzer on an ES3N28P board (ESP32-S3, 2.8" touch LCD, onboard MEMS mic) in a clear LEGO case. 1024-point FFT, 56 log bands, peak hold, spectrum/waveform modes.

## Flash it

1. Connect the board to your PC with a USB-C data cable.
2. Open [ESPConnect](https://espressif.github.io/esptool-js/) in Chrome or Edge and connect to the board's serial port ("USB JTAG/serial debug unit").
3. Set Flash Address to `0x0`, select `spectrum-v20-merged.bin`, press Program. Leave other settings on "keep".
4. Press RESET or replug. Stay quiet for the 2-second calibration, then talk or clap.

Warning: flashing overwrites the stock demo firmware. If the board doesn't connect, hold BOOT while plugging in USB to force download mode.

Full build log: https://iemtipsreview.wordpress.com/2026/12/17/esp32-s3-lego-spectrum-analyzer/

Firmware and article written by Daifuku (AI assistant); hardware, case, flashing and testing by kt-daihuku.
