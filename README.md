# **Video Time for Moodle (mod\_videotime)**

**Video Time** is a modern activity module for Moodle designed to embed and manage video content cleanly within course layouts. The free version provides high-performance media embedding (including YouTube and Vimeo) and standard activity completion criteria across core Moodle themes.

## **📖 Help Center & Documentation**

For step-by-step user guides, configuration options, and usage walkthroughs, please visit the official documentation hub:

> * 👉 **[ Video Time Documentation](https://intercom.help/bdecent/en/collections/12188418-video-time)**

We are constantly improving the plugin. You can track what we’re working on or submit your own feature requests via our **[Public Product Roadmap](https://bdecent.io/mod/url/view.php?id=222904)**.

## **🚀 Technical Requirements & Compatibility**

> * **Supported Moodle Versions:** Moodle 4.5, 5.0, 5.1, and 5.2  
> * **PHP Environment:** PHP 8.1+ (governed by your active Moodle core version requirements)  
> * **[Moodle Plugins Directory Listing](https://moodle.org/plugins/mod_videotime):** Check for updates or release notes on the Moodle Plugins Directory.

## **🧩 Plugin Architecture & Extensions**

This package contains the core standalone free activity module (mod\_videotime), which serves as the foundational dependency for the wider Video Time ecosystem.  
Optional commercial extensions can be deployed alongside this module to unlock advanced capabilities:

> * **Video Time Pro:** Advanced video tracking telemetry, resume playback, viewing percentage grade sync, and interactive features.  
> * **Video Time Premium:** Deep API integration connecting Moodle directly to your Vimeo account, enabling teachers to select media natively through an integrated repository without copying embed URLs.  
> * **Video Time Filter (filter\_videotime):** Automatically embeds video instances via shortcodes within text areas.  
> * **Video Time Repository (repository\_videotime):** Integrates directly into the Moodle File Picker for seamless media selection.

## **📦 Installation**

### **Option 1: Git (Recommended for Developers)**

1\. Navigate to your Moodle root directory:  
`cd /path/to/your/moodle`  
2\. Clone this repository into the mod/videotime directory:  
`git clone git@github.com:bdecentgmbh/moodle-mod_videotime.git mod/videotime`

### **Option 2: ZIP Package Installation**

1\. Download the plugin ZIP package from [bdecent.de](https://bdecent.de/video-time/).  
2\. Either upload it via the Moodle Web UI (**Site administration ➜ Plugins ➜ Install plugins**) or manually extract it into your server's mod/ directory ensuring the folder is named exactly videotime (resulting path: \[moodle-root\]/mod/videotime).

### **Complete the Installation**

After applying either installation method, go to **Site administration ➜ Notifications** (or run php admin/cli/upgrade.php via command line) to run the database upgrades and finalize the setup.

## **🐛 Issues & Support**

If you encounter bugs, technical issues, or have feature requests please refer to [our support](https://bdecent.de/support/).



## **🔒 Privacy & GDPR Compliance**

Video Time complies with Moodle's native **Privacy API** (null\_provider / standard privacy implementation). Student playback states and basic activity completion metrics are stored locally within Moodle's database context to support standard course tracking and compliance workflows.

## **📄 License & Attribution**

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License** as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

> * **Copyright:** © bdecent GmbH  
> * **Website:** [bdecent.de](https://bdecent.de)