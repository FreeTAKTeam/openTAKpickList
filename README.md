# 'openTAKpickList' - Team Awareness Kit (TAK) - related resources and links.

This is a list of web resources, hardware and software that can be used in conjunction with the Team Awareness Kit (TAK) platform.

## Official TAK Resources
* [TAK Product Center](https://tak.gov) - The official TAK Product Center
* [TAK Promo Video - YouTube](https://www.youtube.com/watch?v=tojMXYMVdyw)

## Community TAK Resources
* [CivTAK.org Website](https://www.civtak.org)
* [TAK JumpStart Wiki on Reddit](https://www.reddit.com/r/ATAK/wiki/index) - A community wiki on Reddit
* [CivTAK Wiki](https://wiki.civtak.org/index.php) * Needs updating.

## TAK Binaries and Source Code (TPC)
Released by the TAK Product Center (TPC)

* Android Team Awareness Kit (ATAK) - CIV - [Google Play](https://play.google.com/store/apps/details?id=com.atakmap.app.civ)
* Android Team Awareness Kit (ATAK) - CIV | Source Code - [GitHub](https://github.com/deptofdefense/AndroidTacticalAssaultKit-CIV)
* TAK Server | Source Code - [GitHub](https://github.com/TAK-Product-Center/Server) | [TAK.GOV](https://tak.gov/) - (Requires registration - some restrictions apply) 

## TAK Plugins (TPC)
Plugins released by the TAK Product Center (TPC) on the Google Play Store and on TAK.gov.

* **WASP**, a plug-in for conducting and coordinating Wide Area Search, including search and extraction, confined space rescue, and victim triage, when responding to incidents such as a natural disaster. - [Google Play](https://play.google.com/store/apps/details?id=com.atakmap.android.wasp.plugin)
* **HAMMER**,  Handheld Acoustic Modem for Mobile Exchanges with Radios (HAMMER) is an ATAK plugin that acts as a software acoustic modem, allowing one to transmit/receive TAK data over voice comms (e.g., via walkie talkies). - [Google Play](https://play.google.com/store/apps/details?id=com.atakmap.android.cot_utility.plugin)
* **Somewear**, Somewear’s compact satellite hotspot and ATAK plugin provide reliable BLOS communication and situational awareness between personnel, assets, interagency partners and operations centers. Somewear supports 100% global coverage across ground, aerial and maritime operations. [Google Play](https://play.google.com/store/apps/details?id=com.somewearlabs.swtak.plugin)
* **TAK-ML**, a platform designed to make it easy to employ machine learning within the TAK ecosystem. TAK-ML provides a library and runtime system that ATAK plugin developers can use to interact with ML models developed in an any of a number of ML frameworks (e.g., [Image](https://tak.gov/plugins/tak-ml-image), [PosMov](https://tak.gov/plugins/tak-ml-pos-mov), [PyTorch](https://tak.gov/plugins/tak-ml-pytorch), [TensorFlow](https://tak.gov/plugins/tak-ml-tf-lite), [Weka](https://tak.gov/plugins/tak-ml-weka)). [TAK.gov](https://tak.gov/plugins/tak-ml)
* **UAS Tool**, a plug-in that provides integration of Unmanned Aircraft Systems (UAS) for enhanced Situational Awareness (SA) and telemetry data, Full Motion Video (FMV), and command and control (C2). [TAK.gov](https://tak.gov/plugins/uas-tool)
* **DataSync**, used to synchronize multiple ATAK devices involved in the same exercise or event. This plug-in requires TAK Server 1.3.3+. TAK Server stores all data for a "mission" in a server side database. Clients may subscribe to a mission to receive dynamic updates when a mission changes, or to synchronize data missed while a given device was disconnected. [TAK.gov](https://tak.gov/plugins/datasync)

## TAK Plugins (Community Developed)
* **atak-forwarder**, forwards packets to/from ATAK over an off-grid communication layer. (Meshtastic) - [GitHub](https://github.com/paulmandal/atak-forwarder), [Binary Repository](https://drive.google.com/drive/folders/1xeKJnn9tmzkkmuDbMp0LCLOV9OzHU-Ex)
* **'Improved' HAMMER Fork**, a customized HAMMER build with performance hacks. - [GitHub](https://github.com/niccellular/hammer), [Binary Repository](https://drive.google.com/drive/folders/11y4tOyomIVV7piBU-AbI77hX5ZpoDk01)
* **OpenTakNavigation**, enables offline routing using graphhopper routing engine and Open Stree Map data. - [GitHub](https://github.com/L-Belluomini/OTN)
* **APRS-TAK**, uses APRSDroid's API to generate PLI/GeoChat within ATAK. - [Github](https://github.com/niccellular/aprstak)
* **BingMaps**, ATAK Plugin to display BingMaps Bird's Eye. - [Github](https://github.com/niccellular/bingmaps)
* **CotMaker**, a simple plugin that creates a CoT from a decimal format GPS coordinate. - [Github](https://github.com/niccellular/cotmaker) 
* **FreeTAKMumla**, a ATAK plugin that displays a PPT button for Mumla Android. - [Github](https://github.com/FreeTAKTeam/FreeTAKMumla_Plugin)

## TAK Utilities (TPC)
Standalone applications released by the TAK Product Center (TPC) on the Google Play Store and on TAK.gov.

* **TAK Tracker**, is a “send only” version of ATAK. - [Google Play](https://play.google.com/store/apps/details?id=gov.tak.taktracker)

## TAK Utilities (Community Developed)
* **cotbeacon**, standalone SA tracking app.- [GitHub (Discontinued)](#)
* **cotgenerator**, generates CoTs on a server, great for testing servers and annoying users. - [GitHub (Discontinued)](#)
* **FreeTAKUAS**, controls DJI drones and output's CoT to server and multicast. With RTSP video streaming support. - [Google Play](https://play.google.com/store/apps/details?id=org.FreeTak.FreeTAKUAS), [GitHub](https://github.com/FreeTAKTeam/FreeTAKUAS)


## TAK Server Software (Free/Open Source)
* **FreeTAKServer**, a implementation of the TAK Server for devices like ATAK, WinTAK, and ITAK, it is cross-platform and runs from a multi node installation on AWS down to the Android edition. It's free and open source (released under the Eclipse Public License). - [GitHub](https://github.com/FreeTAKTeam/FreeTakServer)
* **GoATAK**, Golang implementation of ATAK server/CoT router aimed to test some ideas about CoT message routing. - [GitHub](https://github.com/kdudkov/goatak)
* **taky**, a simple Python TAK Server. - [GitHub](https://github.com/tkuester/taky)
* **MultiTAK**, a simple TAK server written in Javascript that relays messages between networks and servers. - [GitHub](https://github.com/vidterra/multitak)
* **OpenTAKRouter**, an Open Source Cursor-on-Target router with support for ATAK. (w/ native Windows 10 support) - [GitHub](https://github.com/darkplusplus/opentakrouter/releases)
* **OpenTAKServer**, an open source TAK Server for ATAK, iTAK, and WinTAK written in Python, with a web UI, client certificate enrollment, data packages and video streaming. It runs on servers and single-board computers such as the Raspberry Pi. Released under the GPL-3.0. - [GitHub](https://github.com/brian7704/OpenTAKServer), [Docs](https://docs.opentakserver.io)
* **C4 Raven**, a free, self-hosted TAK server for ATAK, iTAK, WinTAK and TAKX, written in Python and built on OpenTAKServer. It installs with one command on Ubuntu or Rocky/RHEL 9, in Docker or Podman, or from an offline bundle, and includes a web admin console, QR code device enrollment and Federation Hub support. Released under the GPL-3.0. - [GitHub](https://github.com/C4-Raven/c4raven-server-setup), [Docs](https://c4-raven.github.io)

## TAK Server Providers (Commercial / Paid)
* **PAR TeamConnect**, _TeamConnect- Sit(x)™ is a Next Generation TAK Server-as-a-Service solution hosted in the FedRAMP compliant AWS GovCloud_ - [Website](https://parteamconnect.com)
* **ArgusTAK**, _a cloud based TAK server that's simple, secure and reliable_ - [Website](https://argustak.com)
* **TAKGRID**, _hosted official TAK Server with CloudTAK, chat and video on every plan_ - [Website](https://takgrid.com/)

## TAK Development Tools & Server-Side Stuff
* **FreeTAKServer Manager**, a Windows FTS Installer / Uninstaller GUI - [Github](https://github.com/Cale-Torino/FreeTAKServer_Manager)
* **tak.js**, Lightweight JavaScript library for parsing and manipulating TAK messages, primarily Cursor-on-Target (COT) - [GitHub](https://github.com/vidterra/tak.js)
* **aprscot**, APRS Cursor-on-Target Gateway. - [GitHub](https://github.com/ampledata/aprscot)
* **adsbcot**, ADS-B to Cursor on Target (CoT) Gateway for ATAK & WinTAK SA platforms. - [GitHub](https://github.com/ampledata/adsbcot)
* **adsbxcot**, ADS-B Exchange Cursor on Target Gateway transforms ADS-B Exchange Aircraft API Objects to Cursor on Target PLI - [GitHub](https://github.com/ampledata/adsbxcot)
* **pytak**, Python Team Awareness Kit (PyTAK) is a Python Module for creating TAK clients_ - [GitHub](https://github.com/ampledata/pytak)
* **stratuxcot**, Stratux Cursor on Target Gateway - [GitHub](https://github.com/ampledata/stratuxcot)
* **inrcot**, Garmin inReach to Cursor on Target (CoT) Gateway for Situational Awareness (SA) tools like ATAK, WinTAK, RaptorX, COPERS, et al. - [GitHub](https://github.com/ampledata/inrcot)

## Unofficial TAK Binary & Plugin Mirrors (TAK CIV Community Member Maintained)

### Android
* **ATAK Binaries** - [Google Drive](https://drive.google.com/drive/u/3/folders/1nf97w1N870gm4PYPEEwO78OLPt8J9Ty7)
* **ATAK Support Plugins** - [Google Drive](https://drive.google.com/drive/u/3/folders/1PmCiWlHvIWXdW7pcudCFg6irghvOn6Ah)

### Windows
* **WinTAK Binaries** - [Google Drive](https://drive.google.com/drive/u/3/folders/1_UeEcZLVl81tbH5gSMpH4iY_XB_uuseb)
* **WinTAK Support Plugins** - [Google Drive](https://drive.google.com/drive/u/3/folders/1M1pVLvCxh5keB5V_tXz4MNqTqH8PFC-i)

## Map Sources

* [**A collection of maps for ATAK** - GitHub](https://github.com/joshuafuller/ATAK-Maps)

## TAK Community Discussion, Chat and Resources
* [TAK Community on Reddit](https://www.reddit.com/r/ATAK/)
* [TAK Community on Discord](https://discord.gg/xTdEcpc)
* [TAK Community Server List](https://www.reddit.com/r/ATAK/wiki/index/community-servers)
* [Reddit TAK JumpStart Wiki](https://www.reddit.com/r/ATAK/wiki/index)
* [The openTAKpickList](https://github.com/FreeTAKTeam/openTAKpickList) - You're here right now.

## Hardware and Software Pick List

### Small Single Board Computers (SBC's) / Microservers
* **Raspberry Pi** - [Website](https://www.raspberrypi.org/)

#### Full Pi Kits and Accessories
* **CanaKit Raspberry Pi 4 Basic Kit (8GB RAM)** - [Amazon](https://www.amazon.com/CanaKit-Raspberry-Basic-Kit-8GB/dp/B08DJ9MLHV)
* **Argon NEO Raspberry Pi 4 Case** - [Amazon](https://www.amazon.com/Argon-Raspberry-Heatsink-Supports-Accessible/dp/B07WMG27T7)

### GPS

* **VK172 USB GPS Dongle (GPS/GLONASS), this USB module can support Windows, Android, Linux, Raspberry PI, Google Earth and WinTAK.** - [Amazon](https://www.amazon.com/Navigation-Glonass-Stratux-10-Raspberry/dp/B07QRGK7ZK)

### Off-Grid Mesh Communicators
* **Meshtastic** - [Website](https://meshtastic.org), [Hardware](https://meshtastic.org/docs/hardware)
* **goTenna** - [Website](https://gotenna.com)
* **Radacat** - [Website](https://radacat.com), [eBay](https://www.ebay.com/itm/153894533155)

### Screen Casting
* **scrcpy**, display and control your Android device. Useful for high-speed, low-latency screen casting for Android devices. Easily cast your ATAK screen on a big LCD TV or projector with no additional applications needed. (_Requires **Developer Option** enabled to work._) - [GitHub](https://github.com/Genymobile/scrcpy)

### Radio
* **Retevis** - [Website](https://www.retevis.com/handheld-radios)
* **BTech** - [BTECH APRS-K1 Cable (Amazon)](https://www.amazon.com/BTECH-APRS-K1-Interface-APRSDroid-Compatible/dp/B01LMIBAZW)
* **airMAX RocketM 2** - [Specs](https://store.ui.com/products/rocket-m2), [Amazon](https://www.amazon.com/Ubiquiti-ROCKETM2-2-4GHz-AirMax-BaseStation/dp/B004EHSP3Y), [AREDN®](https://arednmesh.readthedocs.io/en/latest/arednGettingStarted/aredn_overview.html)

### Range Finders
* **TruPulse 360 Laser Rangefinder** (w/ Bluetooth) - [Website](https://www.lasertech.com/TruPulse-Laser-Rangefinder.aspx)

## Field Gear and Accessories

### Mobile Devices (Phones)
* **Samsung Galaxy S5 and above** - Samsung Galaxy flagship devices work best with ATAK.
* **Blackview BV6600** - [Website](https://store.blackview.hk/products/blackview-bv6600-8580mah-4g-rugged-smartphone)


### End-User Devices Cases

#### OG Cases
* **Jugggernaut Case** - [Smartphone Cases](https://juggernautcase.com/)
* **Kagwerks** - [Operator Kits and Cases](https://kagwerks.com/collections/operators-kits)

#### AliExpress / Chinesium EUD Accessories

* **TACTICAL EUD Holder** - [AliExpress](https://www.aliexpress.com/item/2251832823235692.html)
* **Carrier Plate Panel for Tactical Vest** - [AliExpress](https://www.aliexpress.com/item/1005001643838775.html)

## TAK Product Center Plugins - CIV (USG)
These plugins are available from the TAK Product Center at [tak.gov](https://tak.gov). With updated _actual_ descriptions from TPC. As there are some inaccuracies on the original pull. Plugins names are in **bold**.

* **ADSB** - ADSB is to allow for a FlightAware USB stick to provide input into ATAK and allow for aircraft equipped with ADS-B transponders to be displayed on the map. The map can be conveniently panned and zoomed to aircraft locations and this same data to be pumped back into a TAK server or local mesh network.
* **ARES-N** - Augmented Reality System for Navigation (ARES-N) capability is a suite of APKs (ARES-N, ATAK, AR Repeater and VNS) to deliver a hands-free, heads-up route with turn-by-turn navigation. Originally funded by the Combating Terrorism Technical Support Office (CTTSO) and directed by end-users from AFSOC. 
* **Beartooth** - The purpose of the Beartooth ATAK plug-in is to use the Beartooth radios as a network transport for simple situation awareness data (e.g., PLI, Chat, PTT audio). One Beartooth device with a secondary network (e.g., TAK Server) will proxy blue force tracks it receives over Beartooth to the secondary network.
* **Chokepoint** analyzes road networks to determine the minimum resources required to isolate a region, and can be used to setup perimeters for force protection, threat containment, sensor deployment, etc.
* ATAK **Cloud** Owncloud/FTP server integration. Allows users to upload and download files and data packages to and from a remote file server.
* **Compass Nav** tool provides access to the legacy compass tool in ATAK.  This plug-in will also override the functionality of the Quick Nav tool.
* **Data Synchronization** plug-in is used to synchronize multiple ATAK devices involved in the same exercise or event. This plug-in should be utilized in conjunction with the latest TAK Server version and no earlier than 1.3.3+. TAK Server stores all data for a "mission" in a server-side database. 
* **DSM Manager** allows integration of user generated elevation products such as Pix4D elevation geotiff and shows coverage.
* **ESChat** plugin only an on screen PTT button widget to initiate PTT calls in the ESChat app."
* The Execution Checklist (**ExCheck**) plug-in allows users to monitor and update the status of a shared checklist that is hosted out on a TAK Server.  Each checklist is an instance of a template that defines several tasks to be completed.
* **GEEP** provides access to GEEP (Google Earth Enterprise) offline imagery and terrain exports.
* **GEO TAK CAM** is a camera plug-in used to capture images with geospatial metadata. This currently exists as both an organic ATAK plug-in and as a separate application. Both function the same way but serve different use cases.
* **goTenna** ATAK plug-in is to use goTenna Pro X radios to create a tactical mesh network for situational awareness data (e.g., PLI such as location, points, routes, etc.) and chat when off-grid (see www.gotennapro.com for more details). A goTenna user with a connection to a secondary network (e.g., TAK Server via LTE) will proxy blue force tracks, points and chat it receives from goTenna to the secondary network via the End User Device (EUD).  Each ATAK version (e.g., 3.8, 3.10, MIL, CIV, etc.) requires a different goTenna ATAK plug-in.
* **GRG Builder** is a tool for creating GRG (KMZ) files using a snapshot of high-resolution map imagery with map items, file overlays, and optional snapshot information, map scale, compass, crosshair and an MGRS grid.
* **GvLF Streamer** a DTED Streamer that provides an interface for downloading compressed DTED data from a TAK server with GvLF installed.
* **Heads Up Display (HUD)** plug-in is used to connect ATAK to HUD devices. The plug-in allows the user to set filters to specify what data should be transmitted to the HUD. Navigational routes may also be transmitted to the HUD. The plug-in provides a start "Sync" button to send data to the HUD, based on the user filters.
* The **Last Known Location** plug-in logs all user's location details connected to the same network. If a user drops off the network, that user can be queried using the plug-in and view the last location it sent out before the user dropped off. 
* **Milestone** gives the ability to query a Milestone server and start a live video feed.
* **OCEUS VPN** tells ATAK that the state of the VPN has changed and trigger a refresh across all of the network interface.
* **Pager** is a tool for no notice callouts and for tracking personnel accountability to events within or in proximity to a defined location.
* ATAK **Quantized Mesh** elevation data integration using the specification provided by Cesium.
* **QuickChat** plug-in integrates with the messaging system of ATAK to allow displaying a large dialog banner when certain/specific messages are received or messages from high priority users. High priority users are determined based on a predefined list built into the plug-in with the ability to add or remove from the list later. 
* **Quick Log** allows you to take and store quick notes such as reminders or observations you've made that you need to remember. TAK sticky notes.
* **TAK Chat** plug-in is used to chat securely with other systems via XMPP.  Since XMPP is a standard, this plug-in can chat with other applications and platforms, including non TAK products.
* **Track Export** plug-in adds support for exporting data including track logs to various formats including KML/Z, GPX and others.
* The **UAS Tool** is a plug-in that provides integration of Unmanned Aircraft Systems (UAS) for enhanced Situational Awareness (SA) and telemetry data, Full Motion Video (FMV), and command and control (C2).
* **Vehicle Navigation System (VNS**) plug-in performs three major functions. First, it provides three different route planner implementations to ATAK; Google Directions, PAR Government's private routing server and offline routing. Second, it augments ATAK route navigation with turn-by-turn directions and dynamic re-routing. The last major function is an emergency quick navigation, allowing route navigation to be immediately re-routed to a pre-planned point.
* **WAVE** plug-in provides secure Voice over IP (VoIP) using Motorola WAVE technology. This plug-in allows ATAK users to communicate via WAVE without leaving the ATAK application. A WAVE Proxy server supporting the "ATAK Wave license" is required.
* **Wx Report** plug-in provides ATAK users with the capabilities to query for the weather forecast at a given location and add weather overlays to the map. The weather query displays current conditions (NOAA/Yahoo data), as well as the 10-day projected forecast.
* The **ICE** Voice Plug-in is a serverless voice software application that allows push to talk communication between teams over IP and MANET networks, integration and interoperability with Combat Net Radios via direct connect (Silvus, Trellisware)or donor attached via a radio gateway.  The next release will feature the creation of ad hoc voice channels for one to one or one to many based.  The ad hoc channels can be created from the contact list, GeoChat or by creating a geo-fence on the map application. The ICE Voice Plug-in will also integrate with the COTS ICE Server as well as the COTS ICE Desktop and Mobile client.
* The **Munter** Tool is used to calculate the time required to traverse a route based on the distance traveled, travel method, and elevation gain/loss.
* **Neon** plug-in provides GPS-denied tracking using TRX Neon Tracking Devices and the Neon Location Service.  The Neon Location Service combines inertial motion, Android GPS locations and externally connected device locations to provide a continuous location and altitude for the ATAK interface.
* Provides a **SIP** capability for ATAK based on native Android libraries specifically for Voice over IP servers such as Asterisk and FreeSIP.
* **Somewear**’s compact satellite hotspot and ATAK plugin provide reliable BLOS communication and situational awareness between personnel, assets, interagency partners and operations centers. Somewear supports 100% global coverage across ground, aerial and maritime operations. [https://www.somewearlabs.com/government](https://www.somewearlabs.com/government)

# References

* TAK Product Center - [tak.gov]
* Original openTAKPickList (V1) - [Link](https://github.com/FreeTAKTeam/openTAKpickList/blob/00e2e3e11df6bbe73dbf740c1e3aec648f452cdc/README.md)
* TAK Discord Community Feedback
* Reddit TAK JumpStart Wiki
* CivTAK.org Wiki
