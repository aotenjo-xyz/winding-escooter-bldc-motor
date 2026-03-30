# Winding an E-Scooter BLDC Motor
<img width="1456" height="1010" alt="Winding an E-Scooter BLDC Motor" src="https://github.com/user-attachments/assets/0656790e-3542-4459-9f3b-836d77297861" />

I’m currently pushing my DIY winding machine to its limits. The goal: scale up from small drone motors to the heavy-duty stators found in e-scooters.

![lv_0_20260329112031](https://github.com/user-attachments/assets/0db07cbd-0c3a-4c91-800d-dba28d131cc2)

## The Mechanical Overhaul
Compared to standard drone motors, these stators are significantly thicker and heavier. My previous version handled 41mm to 83mm diameters with ease, but to move these beasts, we need some serious mechanical upgrades.

To handle the increased payload and torque, I’m swapping out the old T8 lead screw for a ball screw linear rail guide. This is the kind of hardware you usually see in industrial CNC machines, and it’s going to provide the rigidity and precision we need for these larger stators.

To get the precision I needed for this build, I sourced my custom components from [JLCCNC](https://jlccnc.com/?from=yuchi), my go-to CNC fabrication service.

![IMG20260325182011](https://github.com/user-attachments/assets/45052da7-bf89-46d4-af77-4d5cc36d4b54)

For the core of the rotation assembly. A 25mm diameter shaft will serve as the main stator axis. To ensure there is absolutely zero play, I installed it into these bearings and the timing gear using a freeze fit.

<img width="1021" height="904" alt="Screenshot from 2026-03-30 07-23-07" src="https://github.com/user-attachments/assets/a5d696a9-abe4-4578-a2ad-1fb7ddf17286" />

## The Torque Test: BE4108 vs. 3.95kg
One of my biggest concerns was whether this BE4108 gimbal motor could actually handle the inertia of a 3.95 kg e-scooter stator. 
To my surprise, it’s proving to be up to the task.
I’m currently running it under closed-loop angle control, with the driver-side voltage limited to just 3V. 
There’s some visible wobbling—I’ll definitely need to spend some time optimizing the PID gains to smooth out the motion—but the core takeaway is that the BE4108 has more than enough torque to manage this heavy payload.

<img width="1920" height="1080" alt="Screenshot from 2026-03-30 12-30-19" src="https://github.com/user-attachments/assets/b59b486f-4c59-4a2f-b11e-5e66946dc9ed" />

## The "No-Pneumatics" Challenge
When you're winding a large stator with high torque, preventing horizontal vibration is critical for a smooth, consistent wind. 
Industrial machines usually solve this by clamping the stator from the back or side using pneumatic actuators.

<img width="1599" height="922" alt="Screenshot from 2026-03-30 07-25-16" src="https://github.com/user-attachments/assets/cfbaa692-14c5-4eba-94fc-c20f1bc51eee" />

For a DIY build, however, pneumatics feel like overkill—they add too much cost and complexity. Instead, I want to tackle this using a purely mechanical approach with these gears.

<img width="1230" height="814" alt="Screenshot from 2026-03-30 07-24-52" src="https://github.com/user-attachments/assets/a509e61f-d8ae-48ef-9fe0-2d5ffb00298f" />

To be honest, I haven’t finalized the entire design yet, and I'm not 100% sure if this specific gear-driven mechanism will work. 
But my goal for the next iteration is to reach a minimum viable build and put this theory to the test.
If you have a project of your own that needs professional-grade parts, JLCCNC is an awesome choice. They offer high-quality fabrication, competitive pricing, and incredibly fast production times—all with the transparency you need when designing complex assemblies.

Thank you so much for reading!

For more about this project, go to the links below:  
[Website](https://aotenjo.xyz) | [YouTube](https://www.youtube.com/@yuchi0.1) | [Instagram](https://www.instagram.com/aotenjo.xyz) | [TikTok](https://www.tiktok.com/@yuchi0.1)
