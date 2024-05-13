"HCU" stands for "Hydraulic Control Unit." The Hydraulic Control Unit controls the operation of electric 12V valves on the manifold of the pilot system.

# Pinout connector
![hcu_pinout](https://github.com/Laixer/Glonax/assets/46600362/9b84e5cd-23e7-4d97-ba28-301a559e46ca)

The connector is a Deutsch [DRT series 64-pin connector.](https://www.te.com/en/product-DRC23-40PA-N012.html)

# Pinout to channels
The pinout to channels on the HCU chip is as follows:
![hcu_pinout_channel](https://github.com/Laixer/Glonax/assets/46600362/87b3f7f6-d0ea-492a-b439-2914b4cd5f19)

# Pinpout to valves
The pinout/channels to the valves are as follows:
| | V | 1 | 2 | 3 | 4 | V | 5 | 6 | 7 | 8 |
| -------- | ------- | -------- | ------- | -------- | ------- | -------- | ------- | -------- | ------- | ------- |
| 1 | NC | boom_up	| slew_left	| track_right_forward	| track_left_forward	| NC	| arm_out	| bucket_up	| NC	| NC |
| 2 | NC	| boom_up	| slew_left	| track_right_forward	| track_left_forward	| NC	| arm_out	| bucket_up	| NC	| NC |
| 3 | 24V+	| boom_down	| slew_right	| track_right_backward	| track_left_backward	| 12V+	| arm_in	| bucket_down	| NC	| NC |
| 4 | 24V-	| boom_down	| slew_right	| track_right_backward	| track_left_backward	| 12V-	| arm_in	| bucket_down	| NC	| NC |

# Version control
* 1.1: HCU_schematic: https://laixer.sharepoint.com/:b:/s/laixerequipment/EXBC-ySzmytGvUYxWLg-PZsBwuaWSVdsJ45aVu2DBscYbA?e=iSTt6T
* 1.0: HCU_schematic: https://laixer.sharepoint.com/:b:/s/laixerequipment/ESvtzuKFU_FBl4eG0XUYx-0BMPYLPR6YUY7hPvvFpqZ7Dw?e=GqP6gF
