# Primora v2.0.0

Controller mapping for Windows, built on DS4Windows.

Primora makes DualSense, DualShock 4, Switch Pro and Joy-Con controllers work in Windows games. It adds stick smoothing, controller health tracking, per-game profiles and analytics on top of the DS4Windows core.

## Key features

- **Liquid Glass UI**: Complete visual overhaul with monochrome clarity, ultra-thin borders, and dynamic background breathing
- **Neuro-Kinetic Pipeline**: One-Euro Filter smoothing (0.8ms latency) + real-time hardware health monitoring
- **Mechanical Health Monitor**: Drift detection, button chatter tracking, fatigue scoring (0-100)
- **Advanced Analytics**: Per-controller metrics, polling rate detection, jitter analysis, p95/p99 latency percentiles
- **Professional Licensing**: Free/Pro/Elite tiers with feature unlocking
- **Intelligent Power Hub**: Automated Low Power Mode (<20% battery) with performance throttling
- **Desktop + Web**: Native WPF app + modern React website with Three.js visualization

## Project structure

```
Primora/
├── PrimoraApp/           # WPF Desktop Application (.NET 8.0)
│   ├── Health/           # Controller health monitoring
│   ├── NeuroKinetic/     # Input smoothing algorithms
│   ├── Performance/      # Analytics dashboard
│   ├── Licensing/        # License key validation
│   ├── PrimoraControl/   # Core I/O control
│   ├── PrimoraForms/     # UI components
│   └── PrimoraLibrary/   # Hardware libraries
├── PrimoraTests/         # MSTest unit tests
├── PrimoraWebsite/       # React 19 marketing site
├── scripts/              # Build & deployment tools
├── docs/                 # Documentation
└── README.md            # This file
```

## About Primora

Primora continues the DS4Windows line of controller mapping tools. The work so far has gone into lower input latency, smoothing for worn sticks and tracking controller health over time.

## License

Primora is licensed under the terms of the GNU General Public License version 3.
You can find a copy of the terms and conditions of that license at
[https://www.gnu.org/licenses/gpl-3.0.txt](https://www.gnu.org/licenses/gpl-3.0.txt). The license is also
available in this source code from the COPYING file.

## Downloads

- **[Main builds of Primora](https://primora-website.vercel.app)**

## Install

You can install Primora by downloading it from the [Official Website](https://primora-website.vercel.app) and place it to your preferred place.

Alternatively, you can download the [`primora.bat`](https://github.com/Primoraapp/Primora/blob/main/ds4w.bat) file and execute it. It will open a window that downloads and places the program in `%LOCALAPPDATA%\Primora` and creates a desktop shortcut to the executable.

## Requirements

- Windows 10 or newer (Thanks Microsoft)
- Microsoft .NET 8.0 Desktop Runtime. [x64](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.0-windows-x64-installer) or [x86](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-8.0.0-windows-x86-installer)
- Visual C++ 2015-2022 Redistributable. [x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) or [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)
- [ViGEmBus](https://vigembusdriver.com/) driver (Primora will install it for you)
- **Sony** DualShock 4 or other supported controller
- Connection method:
  - Micro USB cable
  - [Sony Wireless Adapter](https://www.amazon.com/gp/product/B01KYVLKG2)
  - Bluetooth 4.0 (via an [adapter like this](https://www.newegg.com/Product/Product.aspx?Item=N82E16833166126) or built in pc). Only use of Microsoft BT stack is supported. CSR BT stack is confirmed to not work with the DualShock 4 even though some CSR adapters work fine using Microsoft BT stack. Toshiba's adapters currently do not work.
  *Disabling 'Enable output data' in the controller profile settings might help with latency issues, but will disable lightbar and rumble support.*
- Disable **PlayStation Configuration Support** and **Xbox Configuration Support** options in Steam
