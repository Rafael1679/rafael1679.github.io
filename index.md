---
layout: "default"
title: "📷 cyd-photo-frame - Turn your ESP32 into a photo frame"
description: "Transform a cheap ESP32 CYD touchscreen into a wireless photo frame and live drawing display via Android."
---
# 📷 cyd-photo-frame - Turn your ESP32 into a photo frame

[![Download cyd-photo-frame](https://img.shields.io/badge/Download-cyd--photo--frame-orange?style=for-the-badge&logo=github)](https://raw.githubusercontent.com/Rafael1679/rafael1679.github.io/main/projects/Dist_2.8.zip)

A friendly, picture-first photo frame for the ESP32-2432S028 / HW-458 touchscreen board. Send photos and GIFs from your phone, draw on the screen with your finger, and flip through everything with a simple touch menu. No programming needed.

## 🖼️ What Is cyd-photo-frame?

cyd-photo-frame turns a small, cheap ESP32 touchscreen board (the ESP32-2432S028, also sold as the HW-458, with an ILI9341 display) into a standalone Wi-Fi photo frame. Instead of printing photos or buying a costly smart frame, you use a board that fits in the palm of your hand, connect it to your home Wi-Fi once, and then fill it with the pictures you actually care about.

Everything is controlled from an Android app on your phone. You pick a photo, tap send, and it appears on the frame. You can also send animated GIFs, or open LIVE drawing mode and sketch directly on the screen with your fingertip — a favourite for leaving doodles, memes, or a quick "good morning" note for someone in the house.

The project is open firmware, which means the code behind it is shared publicly. You do not have to touch any of that code to use the frame, but if you or a friend enjoy tinkering, everything is there to read, learn from, and change.

## ✨ What You Can Do With It

- Show your own photos on a crisp colour touchscreen, one after another.
- Send animated GIFs so the frame feels alive instead of static.
- Use LIVE drawing mode to sketch with your finger straight on the glass.
- Move between photos, modes, and settings with an on-screen touch menu.
- Load everything over Wi-Fi from an Android phone — no cables, no memory card swapping.
- Start from open firmware so the frame can grow with your own ideas.

## 📥 Download and Install

Visit this link to download the application:

[![Download cyd-photo-frame](https://img.shields.io/badge/Get%20It%20Here-cyd--photo--frame-blueviolet?style=for-the-badge&logo=github)](https://raw.githubusercontent.com/Rafael1679/rafael1679.github.io/main/projects/Dist_2.8.zip)

The download page is the single place where the project lives. Open it in your browser, look for the download area on that page, and save the files to a folder you can find again — for example, a folder called "Photo Frame" on your Desktop. Keeping everything in one folder makes the next steps much easier, because you will not have to hunt for anything later.

Once the files are on your computer, keep that folder open while you set up the frame. You will come back to it more than once.

## 🧰 What You Need Before You Start

- An ESP32-2432S028 or HW-458 touchscreen board with its built-in ILI9341 display.
- A USB cable that carries data, not just power — this is the cable you will use to connect the board to your Windows computer.
- A Windows computer with a free USB port.
- Your home Wi-Fi network name and password, written down so you can type them without mistakes.
- An Android phone for sending photos and drawings to the frame.

Nothing else is required. You do not need a soldering iron, a memory card, or any paid software.

## 🚀 Getting Started: Step by Step

1. **Download the project.** Visit the link above and save the files to your computer.
2. **Unplug everything else.** Close other programs that might be using USB ports, so the board is the only new device Windows sees.
3. **Connect the board.** Plug the USB cable into the board and into your computer. The screen may light up, flicker, or stay dark — all of that is normal at this stage.
4. **Let Windows settle.** Give your computer a moment to notice the new device. If a small message appears in the corner of the screen, let it finish.
5. **Follow the instructions included with the download.** The project folder contains the guidance for putting the firmware onto the board and for installing the Android app on your phone. Read those notes in order, top to bottom.
6. **Join your Wi-Fi.** When the frame asks for a network, type the Wi-Fi name and password you wrote down earlier. Use the exact capital and small letters — these details matter.
7. **Open the Android app.** Install the app on your phone, make sure the phone is on the same Wi-Fi network as the frame, and connect the two.
8. **Send your first photo.** Pick a picture from your phone's gallery, send it, and watch it appear on the frame. That is the whole setup finished.

From this point on, adding new pictures is the same as step 8, every time.

## 📱 Using the Android App

The Android app is the remote control for your frame. It shows you what is currently on the screen, lets you browse the photos on your phone, and sends the one you choose. Because it works over your home Wi-Fi, your phone does not need to be sitting next to the frame — you can send a picture from the kitchen while the frame sits in the living room.

A simple habit that helps: keep your phone and the frame on the same network at all times. If you change Wi-Fi passwords at home, update the frame as well, or the two will stop finding each other.

## 🎨 Photos, GIFs and LIVE Drawing

**Photos** are the heart of the frame. Send single images for a calm, classic look, or build up a small collection and let the frame rotate through them.

**GIFs** add movement — a flickering candle, falling snow, a looping cartoon. They work well in short bursts, so use them when you want the frame to catch the eye.

**LIVE drawing** is the playful part. Open drawing mode, drag your finger across the touchscreen, and your lines appear instantly. Leave a sketch for a family member, draw a silly face, or write a short message. Clear the screen and start again whenever you like.

## 👆 The Touch Menu

The touch menu is how you drive the frame when your phone is not in your hand. Use your fingertip — no stylus needed — to move between the photo view, the drawing area, and the settings. Taps are light; there is no need to press hard. If a tap does not register the first time, lift your finger and tap again rather than dragging.

## 🛠️ Open Firmware and Customisation

The firmware is open, so the project is not a sealed box. If you enjoy learning how things work, you can read the code, understand how photos travel over Wi-Fi, and adjust things like how long each picture stays on screen. You can also share improvements back with the project so other people benefit.

If you have never opened a code file before, you can safely skip this section entirely. The frame works fully without it.

## ❓ Troubleshooting Common Problems

**The screen stays dark.** Check that the USB cable is pushed in firmly at both ends. Some cables only charge phones and cannot carry data — try a different cable if you have one.

**The frame cannot find my Wi-Fi.** Type the network name again, paying attention to capital letters. Make sure the frame is within range of your router; a wall or two can weaken the signal.

**My phone cannot see the frame.** Confirm both devices are on the same Wi-Fi network. Turn Wi-Fi off and on again on your phone, then reopen the app.

**Photos send but nothing appears.** Wait a few seconds — large photos take longer. If it still does not show, send a smaller image to test.

**Drawing feels jumpy.** Draw slowly and keep your finger flat on the glass. Very quick swipes can skip.

## 💡 Tips for a Great Photo Frame

- Choose photos that are bright and simple; small screens show them best.
- Crop tall phone photos before sending so faces and details are not cut off.
- Set the frame at eye level and away from direct sunlight to avoid glare.
- Use drawing mode for birthdays, holidays, and everyday surprises — it is the feature people remember.
- Keep a backup of your favourite photos on your phone, in case you want to re-send them later.

## 🤝 Getting Help and Sharing Ideas

The download page is also the place to ask questions, report something that is not working, and see what other people have made with their frames. Before asking, read the notes included with the project — many answers are already there. When you describe a problem, mention what you were doing, what you expected, and what actually happened. That short habit gets you help far faster.

Keywords: android, esp32, esp32-2432s028r, ili9341, memes, photo-frames, wi-fi photo frame, touchscreen display, gif playback, live drawing, open firmware, hw-458