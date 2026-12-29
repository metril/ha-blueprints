# Home Assistant Blueprints

Automation blueprints for Home Assistant. This repository is private, so Home Assistant cannot import them by URL; copy the files into `config/blueprints/automation/`.

- [Sensor Light](automation/sensor-light/sensor-light.yaml): Controls lights from motion/presence sensors and schedules.
- [Bathroom Humidity Exhaust Fan](automation/bathroom-humidity-exhaust-fan/bathroom-humidity-exhaust-fan.yaml): Runs a bathroom exhaust fan based on humidity changes.
- [Low battery level detection & notification for all battery sensors](automation/low-battery-notification/low-battery-notification.yaml): Reports battery sensors below a threshold.
- [Appliance has finished](automation/appliance-finished/appliance-finished.yaml): Runs actions when a power sensor shows an appliance has finished.
- [Camera Snapshot, AI & Notification on Motion](automation/camera-ai-notification/camera-ai-notification.yaml): Takes snapshots on motion, analyses them with AI and notifies.
- [Z-Wave JS Scene Controller Zooz Zen37 800LR](automation/zooz-zen37-controller/zooz-zen37-controller.yaml): Maps Zooz ZEN37 800LR button events to actions (Z-Wave JS).
- [Frigate Notifications (0.14.0.2y)](automation/frigate-notifications/frigate-notifications.yaml): Sends camera notifications from Frigate.
- [Aqara Magic Cube (Z2M)](automation/aqara-magic-cube/aqara-magic-cube.yaml): Maps Aqara Magic Cube gestures to actions (Zigbee2MQTT).
- [Ring Keypad Automations](automation/ring-keypad/ring-keypad.yaml): Syncs a Ring Keypad with an alarm panel.
- [UniFi Protect Motion / Smart Detection Notifications](automation/unifi-protect-notification/unifi-protect-notification.yaml): Sends UniFi Protect motion and smart detection notifications.
