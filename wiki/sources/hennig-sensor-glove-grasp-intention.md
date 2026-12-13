---
title: "Sensor glove to detect grasp intention for a robotic hand exoskeleton (Hennig et al.) [abstract only]"
type: source
url: https://doi.org/10.1109/BioRob49111.2020.9224463
local_path: raw/2026-12-13-hennig-sensor-glove-grasp-intention-abstract.md
sha256: 9118b068b994f49e9d979a86500b9f3fe8f1c5e268fffe06877c3db47fdf2725
author: "Robert Hennig, Jessica Gantenbein, Jan Dittli, Haotian Chen, Stéphanie P. Lacour, Olivier Lambercy, Roger Gassert"
published: 2020-10-15
ingested: 2026-12-13
venue: "8th IEEE RAS/EMBS International Conference for Biomedical Robotics and Biomechatronics (BioRob 2020), pp. 19-24"
license: "Publisher copyright (IEEE); no open copy of the full text found"
drift_check: "abstract-only capture from the EPFL Infoscience record page, which is rendered by script and bot-protected"
tags: [intention-detection, sensor-glove, tenoexo, hand-exoskeleton, spinal-cord-injury, soft-sensors, eth-zurich, epfl, assistive-robotics, abstract-only]
---

# Sensor glove to detect grasp intention for a robotic hand exoskeleton

> [!warning] Abstract only
> This page is written from the **abstract alone**, as shown on the EPFL Infoscience record. The six-page paper was not read. Unpaywall and OpenAlex list no open copy, and the ETH Research Collection refuses automated access from here. The sensor type and placement, the test protocol, the number of trials and the pilot user's results are all unknown to this page.

## Summary

A conventional glove with soft flexible sensors built in, made to tell an actuated hand exoskeleton when its wearer wants to grasp. The exoskeleton is the **[RELab tenoexo](relab-ethz-tenoexo.md)**, named in the abstract. The glove detects **contact with the object**, so the command is part of the normal reaching movement and needs no separate input. Three able-bodied people tested its accuracy and one person with spinal cord injury, described as a possible end-user, tried it in a pilot.

## Key claims

All from the abstract; no section or table references are available.

- **Built for the tenoexo:** the glove detects "the user's grasp intention for the actuated hand exoskeleton RELab tenoexo by integrating soft flexible sensors into a conventional glove".
- **Method:** "Through contact detection with the object to grasp, the user input can be directly embedded into the regular movement."
- **Accuracy: true positive rate 93.1%, true negative rate 97.6%**, from sensor characterisation and a performance evaluation with **three able-bodied subjects**.
- **Pilot:** one possible end-user with spinal cord injury. It "underlined the potential benefits of the approach" and found aspects "that require further improvements". The abstract gives no numbers for this person and does not say what needed improving.
- The authors claim general feasibility, not clinical benefit. They say current ways of detecting intention often fail to be both robust and intuitive.

## Reading the numbers

This section is the wiki's analysis.

- The complements are a 6.9% miss rate and a 2.4% false-trigger rate. The abstract does not say what one "negative" is (a trial, a time window, a movement), so these cannot be turned into errors per day.
- The accuracy figures come from able-bodied hands. They do not describe performance with an impaired hand.
- Contact detection needs the wearer to bring the hand to the object and press on it. Someone who cannot do that gives no signal.

## Entities mentioned

- [RELab tenoexo](relab-ethz-tenoexo.md), Rehabilitation Engineering Laboratory, ETH Zurich (Hennig, Gantenbein, Dittli, Lambercy, Gassert).
- Laboratory for Soft Bioelectronic Interfaces, EPFL (Chen, Lacour). No entity page. Its gallium strain sensors are described in [Dejace et al.](dejace-gallium-thin-film-motion-sensors.md); **the abstract does not say whether this glove uses that sensor**.

## Concepts touched

- [Assistive robotics](../concepts/robotics/assistive-robotics.md): how a worn hand robot learns what its wearer wants.
- [Tactile sensing](../concepts/robotics/tactile-sensing.md): contact sensing on the person, used as a command.

## Open questions

- Where are the sensors, what do they measure, and how many are there?
- Does the glove also detect the wish to **release**? The abstract speaks only of grasp intention.
- Was the exoskeleton worn and running during the accuracy test? Its own forces could look like contact.
- How did the pilot user with spinal cord injury score?
- Was the glove carried into later versions of the tenoexo?
