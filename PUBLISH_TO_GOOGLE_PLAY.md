# ShattaRP City — Google Play Publishing Guide

## Step 1: Host the app for free (GitHub Pages)

1. Go to https://github.com and create a free account (if you don't have one)
2. Click the + button → "New repository"
3. Name it: shattarp-city
4. Set it to Public
5. Click "Create repository"
6. Upload ALL files from: C:\txData\shattarp-webapp\
   (index.html, manifest.json, sw.js, and the icons/ folder)
7. Go to Settings → Pages → Source: Deploy from branch → main → / (root) → Save
8. Your app will be live at: https://YOUR-USERNAME.github.io/shattarp-city/

## Step 2: Generate the Android APK with PWABuilder

1. Go to: https://www.pwabuilder.com
2. Enter your GitHub Pages URL (from Step 1)
3. Click Start
4. It will scan your PWA — you should get a score of 100/100
5. Click "Package for Stores"
6. Choose "Google Play"
7. Fill in:
   - App name: ShattaRP City
   - Package ID: com.shattarp.city
   - App version: 1.0.0
   - Signing key: Generate New (save the keystore file safely!)
8. Click Generate — it downloads a .zip with your APK + AAB file

## Step 3: Create Google Play Developer Account

1. Go to: https://play.google.com/console
2. Sign in with a Google account
3. Pay the one-time $25 registration fee
4. Accept the Developer Agreement

## Step 4: Submit to Google Play

1. In Play Console → Create app
2. App name: ShattaRP City
3. Language: English
4. App/Game: Game
5. Free/Paid: Free
6. Upload the AAB file from PWABuilder
7. Fill in:
   - Short description: Ghana's #1 FiveM roleplay server companion app
   - Full description: (copy from below)
   - Category: Entertainment
   - Screenshots: Take phone screenshots of the app
   - Icon: Use icons/icon-512.png
   - Feature graphic: 1024x500px banner (create one with Canva)
8. Submit for review — usually approved in 3-7 days

## Play Store Description (copy this):

ShattaRP City is the official companion app for Ghana's #1 FiveM roleplay server.

Drive SHAXI taxis through the streets of Accra, earn Cedis, ride Okada bikes, and live the Ghanaian street life — all inside GTA V.

Features:
- Live server status and player count
- One-tap server IP copy to join instantly
- Full Shatta Radio playlist (Gringo, Dancehall King, Ayoo + more)
- How-to-connect guide for new players
- ShattaRP City news and updates
- Community links

Powered by Shatta Wale. Ghana to the world.

#ShattaRP #FiveM #Ghana #ShattaWale #GTA5

## Your App Files Location:
C:\txData\shattarp-webapp\
