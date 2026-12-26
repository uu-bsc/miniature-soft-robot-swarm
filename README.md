# Miniature Soft Robot Swarm

Miniature soft robots with interchangeable sensors, designed to explore and map as a swarm.

<p align="center">
  <img src="images/01-assembled.png" alt="Assembled robot with the thermal camera module, pronged wheels and front docking magnets." width="640">
</p>

| | |
|---|---|
| **Role** | Mechanical design, sensor port, SLAM, computer vision and object detection |
| **Status** | In progress (2026) |
| **Tools** | SolidWorks, 3D printing (TPU/PLA) |

## Goal

Deploy dozens of small robots that explore an area together. Each robot can carry a different sensor, and the swarm combines the results through collaborative SLAM.

## Design

- **Hybrid body:** a flexible TPU outer shell over a rigid PLA skeleton.
- **Magnetic docking:** cylindrical magnets let robots attach to each other to clear obstacles, then detach.
- **Modular sensor port:** one pin arrangement accepts an infrared time-of-flight sensor, a thermal camera or a vision camera without hardware changes.

## CAD renders

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/02-three-configurations.png" alt="One chassis, three sensor options: OV2640 vision camera, VL53L1X time-of-flight sensor and MLX90640 thermal array."><br><sub>One chassis, three sensor options: OV2640 vision camera, VL53L1X time-of-flight sensor and MLX90640 thermal array.</sub></td>
    <td width="50%" valign="top"><img src="images/03-sensor-modules.png" alt="Each sensor sits in its own housing and plugs into the same port."><br><sub>Each sensor sits in its own housing and plugs into the same port.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/04-sensor-port.png" alt="The shared sensor port on the top cover, with no module fitted."><br><sub>The shared sensor port on the top cover, with no module fitted.</sub></td>
    <td width="50%" valign="top"><img src="images/05-top-cover-removed.png" alt="Top cover removed, showing the PLA skeleton (purple) inside the TPU shell (red)."><br><sub>Top cover removed, showing the PLA skeleton (purple) inside the TPU shell (red).</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/06-skeleton-and-electronics.png" alt="The rigid skeleton carries the controller, battery and motors."><br><sub>The rigid skeleton carries the controller, battery and motors.</sub></td>
    <td width="50%" valign="top"><img src="images/07-exploded.png" alt="Exploded view of the full robot."><br><sub>Exploded view of the full robot.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/08-drivetrain-exploded.png" alt="Exploded drivetrain: gearmotor, encoder, shaft coupling and pronged wheel."><br><sub>Exploded drivetrain: gearmotor, encoder, shaft coupling and pronged wheel.</sub></td>
  </tr>
</table>

## Related

See also my work in the [Bilkent Miniature Robotics Lab](https://github.com/uu-bsc/bilkent-miniature-robotics-lab).
