<img width="400" height="212" alt="Screenshot 2027-01-01 at 18-19-04 LCD Wizard - LVGL UI designer for Arduino displays" src="https://github.com/user-attachments/assets/b21211c6-85db-44ab-88e0-0ecae775b280" />
<img width="400" height="210" alt="Screenshot 2027-01-01 at 18-18-52 LCD Wizard - LVGL UI designer for Arduino displays" src="https://github.com/user-attachments/assets/ad6308c2-f58e-4add-9756-6169100faeaa" />
<img width="400" height="212" alt="Screenshot 2027-01-01 at 18-18-39 LCD Wizard - LVGL UI designer for Arduino displays" src="https://github.com/user-attachments/assets/37bcc25b-b402-4ed1-be70-f189e98a6848" />
<img width="400" height="212" alt="Screenshot 2027-01-01 at 18-19-26 LCD Wizard - LVGL UI designer for Arduino displays" src="https://github.com/user-attachments/assets/7aa3e8b4-5aed-47b3-9444-2cb707e2d9ce" />
<img width="500" height="300" alt="Screenshot 2027-01-01 at 18-19-15 LCD Wizard - LVGL UI designer for Arduino displays" src="https://github.com/user-attachments/assets/726cb190-aa41-4d27-9234-51097899d738" />






# AuraClockWeatherplus
Just a magnificient Clock,Weather tool at ESP32-S3-Touch-LCD-1.9


✨ AuraClockWeatherplus

A sleek, multi-page smart desktop companion built for the ESP32-S3-Touch-LCD-1.9.
AuraClockWeatherplus transforms your compact touchscreen ESP32-S3 board into a versatile desk gadget featuring real-time weather updates, a digital photo frame, ambient visual effects, and interactive hardware controls. Designed with LVGL and LCD Wizard, this project combines utility with eye-catching graphics.
⚠️ Work in Progress: This project is actively under development. Core screens and hardware integrations are functional, with interactive physics features currently in the works!


🖥️ Interface & Features (5 Interactive Pages)

Navigate smoothly across five dedicated screens designed specifically for the 1.9-inch touch display:

1. 🕒 Minimalist Big Clock

• Displays the current time in bold, oversized digits for effortless readability across the room.
• Shows the current date cleanly positioned above the clock.


2. ⛅ Live Weather Station

• Fetches real-time meteorological data powered by the MET Weather API.
• Displays up-to-date local weather conditions and temperature at a glance.

3. 🖼️ SD Card Digital Photo Frame

• Automatically scans and reads all PNG and JPEG images stored inside the /sdcard/photos directory.
• Auto-Slideshow: Transitions seamlessly to the next photo every 9 seconds.
• Touch-to-Skip: Tap anywhere on the screen to immediately advance to the next image.


4. 🌈 Aura Visuals & Hardware Telemetry (In Development)

• Combines a dynamic Aura ambient effect with a secondary clock display and real-time ESP32-S3 CPU temperature monitoring.
• 🚧 Upcoming Feature — 6-Axis Gravity Ball: Soon to feature a color-shifting interactive ball driven by the onboard 6-axis IMU sensor (accelerometer/gyroscope). Tilting the device will roll the ball across the entire screen, creating vibrant visual trails as it passes over the Aura effect.

5. ⚙️ System & Connectivity Settings

• Brightness Control: On-screen slider/controls to adjust the LCD backlight intensity.
• Battery Monitor: Displays live battery status and charge level.
• Wi-Fi Manager: Handles initial network setup and internet connection status.


🛠️ Hardware & Tech Stack

• Microcontroller & Display: Waveshare ESP32-S3-Touch-LCD-1.9 (with onboard 6-axis IMU & microSD slot)
• UI Framework: LVGL (Light and Versatile Graphics Library)
• UI Design Tool: LCD Wizard
• Weather Data: MET Norway Weather API


🗺️ Roadmap

• [x] Page 1: High-visibility Clock & Date UI
• [x] Page 2: MET Weather API integration
• [x] Page 3: SD Card PNG/JPEG viewer with 9s timer & touch skip
• [x] Page 4: Aura visual effect + Clock + CPU Temperature
• [x] Page 5: Brightness, Battery & Wi-Fi setup screen
• [ ] Page 4 Upgrade: Integrate 6-axis IMU sensor to control the color-changing gravity ball physics over the Aura background
• [ ] Code cleanup & final release optimization


📄 License

This project is open-source and available under the MIT License.
