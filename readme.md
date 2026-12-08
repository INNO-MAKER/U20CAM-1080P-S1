# U20CAM-1080P-S1

SKU: U20CAM-1080P-S1

**Product Status: Active (No EOL plan)**

USB 2.0 UVC camera module, up to 1920x1080 @30fps in MJPG, 130° diagonal field of view, manual focus. Plug and play on Windows, Linux, macOS and Android.

![U20CAM-1080P-S1](https://github.com/INNO-MAKER/U20CAM-1080P-S1/blob/main/pictures/1.png)

---

## Technical Specification

<table>
  <thead>
    <tr>
      <th align="left">Category</th>
      <th align="left">Item</th>
      <th align="left">Parameter</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="6">Sensor</td>
      <td>Name</td>
      <td>—</td>
    </tr>
    <tr>
      <td>Size</td>
      <td>1/3 Inch</td>
    </tr>
    <tr>
      <td>Resolution</td>
      <td>1920x1080</td>
    </tr>
    <tr>
      <td>Image Color</td>
      <td>Colours</td>
    </tr>
    <tr>
      <td>Shutter type</td>
      <td>Rolling Shutter</td>
    </tr>
    <tr>
      <td>WDR/HDR</td>
      <td>None</td>
    </tr>
    <tr>
      <td rowspan="10">Lens</td>
      <td>Focus Mode</td>
      <td>Manual-Focus</td>
    </tr>
    <tr>
      <td>F(N) /Aperture</td>
      <td>2.3</td>
    </tr>
    <tr>
      <td>Lens Filter</td>
      <td>650 nm low-pass</td>
    </tr>
    <tr>
      <td>Focal Length</td>
      <td>2.8 mm</td>
    </tr>
    <tr>
      <td>TV DISTORTION</td>
      <td>&lt;-17%</td>
    </tr>
    <tr>
      <td>CRA</td>
      <td>14°</td>
    </tr>
    <tr>
      <td>Lens Diameter</td>
      <td>M12</td>
    </tr>
    <tr>
      <td>Lens Seat Spacing</td>
      <td>18 mm</td>
    </tr>
    <tr>
      <td>FOV-D</td>
      <td>130°</td>
    </tr>
    <tr>
      <td>FOV-H</td>
      <td>106°</td>
    </tr>
    <tr>
      <td rowspan="8">PCB</td>
      <td>Size</td>
      <td>32x32 mm</td>
    </tr>
    <tr>
      <td>Layers</td>
      <td>2 layers</td>
    </tr>
    <tr>
      <td>Mounting Holes</td>
      <td>4 counts, Diameter 2.2 mm</td>
    </tr>
    <tr>
      <td>Trigger</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Strobe Flash</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Night vision</td>
      <td>Reserved</td>
    </tr>
    <tr>
      <td>Microphone</td>
      <td>None</td>
    </tr>
    <tr>
      <td>ESD/EMI</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="2">Interfaces</td>
      <td>Communication Interface</td>
      <td>USB 2.0 High-Speed</td>
    </tr>
    <tr>
      <td>Cable Length</td>
      <td>1 m</td>
    </tr>
    <tr>
      <td rowspan="8">Software</td>
      <td>Device Name</td>
      <td>Innomaker-U20CAM-1080p-S1</td>
    </tr>
    <tr>
      <td>VID/PID</td>
      <td>0x0C45/0x6366</td>
    </tr>
    <tr>
      <td>Communication Standard</td>
      <td>UVC 1.0.0</td>
    </tr>
    <tr>
      <td>Supported format</td>
      <td>YUY2, MJPG</td>
    </tr>
    <tr>
      <td>Supported Resolution/Max Frame rate</td>
      <td>MJPG:<br>1920x1080 @30fps<br>1280x960 @30fps<br>1280x720 @30fps<br>1024x576 @30fps<br>800x600 @30fps<br>640x480 @30fps<br>640x360 @30fps<br>YUYV:<br>1920x1080 @5fps<br>1280x720 @10fps<br>640x480 @30fps<br>640x360 @30fps</td>
    </tr>
    <tr>
      <td>Auto Parameters</td>
      <td>White Balance (Manual Option)<br>Exposure (Manual Option)</td>
    </tr>
    <tr>
      <td>Controllable Parameters</td>
      <td>Brightness, Contrast, Hue, Saturation, Sharpness, Gamma, White Balance, Backlight Comp, Gain, Exposure, PowerLine Frequency, Low Light Compensation</td>
    </tr>
    <tr>
      <td>Support System</td>
      <td>Windows, Linux, macOS, Android</td>
    </tr>
  </tbody>
</table>

---

## Supplementary Notes and Open Issues

- Known limits: None

- Known Issues: None

- Q&A

  Q1： Why does the U20CAM-1080P-S1 experience overexposure, resulting in a completely white image, when used in strong outdoor light?

  A1: The camera was originally designed to support various operating modes, which resulted in suboptimal exposure adjustment for outdoor use. A temporary solution is to disable the auto exposure option via software and manually adjust the exposure to an appropriate level when using the camera outdoors. Versions purchased after November 2025 have already optimized this issue, providing better adaptation to both indoor and outdoor lighting conditions. If your requirements are still not met, please use the 1080P camera with the WDR (Wide Dynamic Range) version. It delivers clear and balanced video in challenging lighting conditions, including backlight, strong contrast, and dim environments, while preserving highlight and shadow details. Link: https://github.com/INNO-MAKER/U20CAM-1080P-WDR

  

  Q2：The PCBA has reserved silkscreen for infrared LEDs and infrared diodes. Can I solder and add the infrared function myself?

  A2: The PCB does indeed have a reserved design for the night vision version. However, in addition to soldering the infrared LEDs, users would also need to replace the lens with one that has an IR-CUT filter. Currently, we have released other series of night vision cameras with IR-CUT filters that can be purchased on Amazon directly. Therefore, we do not recommend that customers solder the infrared LEDs or replace the lens with an IR-CUT filter themselves. Since this camera module has already passed CE, FCC, and UKCA certifications, we will not be changing its PCB shape, and will continue to retain the pads for the infrared LEDs and IR-CUT filter, which will not affect normal usage.

  Link: https://github.com/INNO-MAKER/U20CAM-1080PD-N-S1

---

## Related Repositories

| Resource | Link |
| :--- | :--- |
| Software | [UVC-Camera-Software](https://github.com/INNO-MAKER/UVC-Camera-Software) — how to use UVC cameras on different platforms |
| Troubleshooting | [UVC-Camera-Trouble-Shoot](https://github.com/INNO-MAKER/UVC-Camera-Trouble-Shoot) — common UVC camera issues and troubleshooting |
| Accessories | [UVC-Camera-Accessories](https://github.com/INNO-MAKER/UVC-Camera-Accessories) — cables, connectors and other accessories |
| Case | [U20CAM-CASE](https://github.com/INNO-MAKER/U20CAM-CASE) / [U20-CASE-3232-AAF](https://github.com/INNO-MAKER/U20-CASE-3232-AAF) — aluminum cases for 32x32mm cameras, M12 lens compatible |
| Selection Guide | [UVC-Camera-Models](https://github.com/INNO-MAKER/UVC-Camera-Models) — choose by interface, resolution, frame rate, focus type, WDR/HDR and low-light performance |

---

## Contact Us

| Channel | Contact |
| :--- | :--- |
| Web | [www.inno-maker.com](https://www.inno-maker.com) |
| Sales | `sales@inno-maker.com` |
| Support | `support@inno-maker.com` |

<br>

<p align="center">
  <a href="https://github.com/INNO-MAKER/Buy-From-Amazon"><img src="https://img.shields.io/badge/Shop%20on-Amazon-FF9900?style=for-the-badge" alt="Shop on Amazon"></a>
  &nbsp;&nbsp;
  <a href="https://www.inno-maker.com"><img src="https://img.shields.io/badge/Shop%20on-INNOMAKER-FF9900?style=for-the-badge" alt="Shop on INNOMAKER"></a>
</p>
