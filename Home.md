## Project Title
VocaSense
___

## Problem Statement
Many people face difficulties communicating through audible speech due to speech impairments, neurological conditions, or physical limitations. Although they may still be able to move the muscles involved in forming words, these movements are not easily converted into understandable communication. Existing communication solutions can be expensive, cumbersome, or require alternative input methods. There is a need for an affordable, wearable technology that can detect silently mouthed words and convert them into text and audible speech, without requiring the user to produce sound.
___

## Solution
VocaSense is a wearable device that allows a person to communicate by silently moving their lips to form words, without speaking aloud. First, the user wears the device around their head and adjusts it so that the sensors are placed correctly near the cheeks and jaw. A small speaker is attached near the collar of their clothing. Once the device is switched on, the system checks whether the sensors are working properly and waits for the user to begin.

When the user silently mouths a word, the muscles around their lips, cheeks and jaw move and produce tiny electrical signals. The sensors placed on the skin detect these signals and send them to the system. The signals are then processed to remove unwanted noise and make them easier to understand. A machine learning model studies these signal patterns and compares them with the patterns it has learned from previously recorded words. It then tries to identify which word the user has silently mouthed.

Once the word is recognised, it appears on a connected screen and is converted into speech using a text-to-speech system. The small speaker attached near the user's collar then speaks the word aloud so that people nearby can hear it. If the system cannot recognise the word clearly, it asks the user to try again. After each word, the system waits for the next input and repeats the same process. Initially, VocaSense will be trained to recognise a small set of common words such as HELP, YES, NO, STOP and HELLO.
___

## Additional Information
**Team:** NEUROXX (Team 04)  
**Mentor:** Shivam  
**Cohort:** Maker's Asylum Innovation School 2026, Week 52, Cohort 09 (Residency 21 to 28 December 2026)  
**Members:** Anoushka Rai, Manaswi Dugar, Rohnish Middha, Ronav Pai Panemangalore

**Inspiration and reference projects:**

* [Upside Down Labs Neuro PlayGround Lite](https://docs.upsidedownlabs.tech/hardware/bioamp/neuro-play-ground-lite/index.html)
* [Brain Controlled Car (EEG/EMG)](https://www.instructables.com/Brain-Controlled-Car-EEG-EMG-Robotic-Control/)

**Mentor suggestions from the BoM review:**

1. Make sure you get the right kind of amplifier modules for your sensors.
2. Read through the tutorials for the modules available from Upside Down Labs.
3. Speaking the word out loud may be too complex and need extra hardware; just displaying it could also work.
4. The display can be designed as a badge that the user wears.
___

## TLDR
VocaSense: a wearable that reads the muscle signals of silently mouthed words and turns them into text and speech.
___
