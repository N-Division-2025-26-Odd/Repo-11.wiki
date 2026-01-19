<h2 align="center">Motor and Adaptor Selection – Embodied Energy Evaluation</h2>

<p>
To evaluate the sustainability impact of the selected motors and power electronic adaptors,
an embodied energy analysis was performed. Since exact manufacturer-specific embodied energy
data is not available for electronic and electromechanical components, standard
literature-based volumetric embodied energy values were assumed. This approach is commonly
used for comparative sustainability assessment.
</p>

<table border="1" cellpadding="8" cellspacing="0" align="center">
  <tr>
    <th>Component</th>
    <th>Quantity</th>
    <th>Assumed Dimensions (m)</th>
    <th>Volume (m³)</th>
    <th>Unit Embodied Energy (MJ/m³)</th>
    <th>Total Embodied Energy (MJ)</th>
  </tr>

  <tr>
    <td>N20 DC Gear Motor</td>
    <td>2</td>
    <td>0.026 × 0.012 × 0.010</td>
    <td>6.24 × 10<sup>-6</sup></td>
    <td>2.8 × 10<sup>5</sup></td>
    <td><b>1.75</b></td>
  </tr>

  <tr>
    <td>SG90 Micro Servo Motor</td>
    <td>1</td>
    <td>0.023 × 0.012 × 0.029</td>
    <td>8.0 × 10<sup>-6</sup></td>
    <td>2.2 × 10<sup>5</sup></td>
    <td><b>1.76</b></td>
  </tr>

  <tr>
    <td>MG996R Servo Motor</td>
    <td>1</td>
    <td>0.040 × 0.020 × 0.040</td>
    <td>3.2 × 10<sup>-5</sup></td>
    <td>2.2 × 10<sup>5</sup></td>
    <td><b>7.04</b></td>
  </tr>

  <tr>
    <td>L298N Motor Driver</td>
    <td>1</td>
    <td>0.043 × 0.043 × 0.027</td>
    <td>4.99 × 10<sup>-5</sup></td>
    <td>2.5 × 10<sup>5</sup></td>
    <td><b>12.48</b></td>
  </tr>

  <tr>
    <td>20A 300W Buck Converter</td>
    <td>1</td>
    <td>0.060 × 0.045 × 0.015</td>
    <td>4.05 × 10<sup>-5</sup></td>
    <td>2.5 × 10<sup>5</sup></td>
    <td><b>10.13</b></td>
  </tr>

  <tr>
    <td>XL4015 Buck Converter</td>
    <td>1</td>
    <td>0.050 × 0.030 × 0.015</td>
    <td>2.25 × 10<sup>-5</sup></td>
    <td>2.5 × 10<sup>5</sup></td>
    <td><b>5.63</b></td>
  </tr>

  <tr>
    <td colspan="5" align="right"><b>Total Embodied Energy</b></td>
    <td><b>38.79 MJ</b></td>
  </tr>
</table>

<h3>Justification for Selection</h3>
<ul>
  <li>N20 DC motors were selected for compact size and low embodied energy.</li>
  <li>SG90 and MG996R servo motors provide precise motion required for transformation.</li>
  <li>L298N motor driver ensures reliable motor control with moderate embodied energy.</li>
  <li>Buck converters improve power efficiency, reducing operational energy losses.</li>
  <li>The selected components balance performance, availability, cost, and sustainability.</li>
</ul>

<p>
<b>Note:</b> Embodied energy values for motors and adaptors were estimated using
literature-based volumetric embodied energy values due to the absence of
manufacturer-specific embodied energy data.
</p>

<h2 align="center">Torque and Power Requirement Analysis</h2>

<h3>1. Torque Requirement Calculation</h3>

<p>
The torque required for the robot is calculated based on the total weight of the 3D printed
model along with the electronic components.
</p>

<ul>
  <li>Total weight of robot ≈ <b>0.7 kg</b></li>
  <li>Number of drive motors = <b>2</b></li>
  <li>Wheel radius = <b>0.025 m</b></li>
  <li>Acceleration due to gravity (g) = <b>9.81 m/s²</b></li>
</ul>

<p><b>Total force required:</b></p>
<p>F = m × g = 0.7 × 9.81 = <b>6.87 N</b></p>

<p><b>Force per motor:</b></p>
<p>F<sub>motor</sub> = 6.87 / 2 = <b>3.44 N</b></p>

<p><b>Required torque per motor:</b></p>
<p>T = F × r = 3.44 × 0.025 = <b>0.086 Nm</b></p>

<p>
The selected <b>N20 DC gear motor (100 RPM, 6 V)</b> provides a rated torque of approximately
<b>0.15 Nm</b>, which is greater than the required torque.
</p>

<p><b>Conclusion:</b> The selected N20 motor provides sufficient torque for the application.</p>

<hr>

<h3>2. Stall Current Estimation (Worst Case)</h3>

<p>
To ensure safe power system design, the maximum stall current of all components is estimated
under worst-case operating conditions.
</p>

<table border="1" cellpadding="8" cellspacing="0">
  <tr>
    <th>Component</th>
    <th>Quantity</th>
    <th>Stall Current per Unit (A)</th>
    <th>Total Current (A)</th>
  </tr>

  <tr>
    <td>N20 DC Motor</td>
    <td>2</td>
    <td>3.0</td>
    <td>6.0</td>
  </tr>

  <tr>
    <td>MG996R Servo Motor</td>
    <td>1</td>
    <td>2.5</td>
    <td>2.5</td>
  </tr>

  <tr>
    <td>SG90 Servo Motor</td>
    <td>1</td>
    <td>1.0</td>
    <td>1.0</td>
  </tr>

  <tr>
    <td>L298N Motor Driver</td>
    <td>1</td>
    <td>0.5</td>
    <td>0.5</td>
  </tr>

  <tr>
    <td>ESP32 + MPU6050</td>
    <td>1</td>
    <td>0.5</td>
    <td>0.5</td>
  </tr>

  <tr>
    <td colspan="3" align="right"><b>Total Maximum Current</b></td>
    <td><b>10.5 A</b></td>
  </tr>
</table>

<p>
The system may draw up to <b>10 A</b> under worst-case stall and transformation conditions.
Therefore, a <b>20 A buck converter</b> is selected to provide sufficient current headroom
and safe operation.
</p>

<hr>

<h3>3. Power Supply and Adapter Selection</h3>

<p>
A separate buck converter is used to supply <b>5 V</b> to servos and control electronics
to avoid voltage fluctuations caused by motor operation.
</p>

<p><b>Maximum power requirement:</b></p>
<p>P = V × I = 6 × 10 = <b>60 W</b></p>

<p>
Considering safety margin and transient current rise, a <b>65 W adapter</b> is selected
to ensure reliable operation.
</p>

<hr>

<h3>Final Engineering Justification</h3>

<p>
Torque analysis confirms that the selected N20 DC motors are capable of driving the robot
under full load conditions. Stall current estimation indicates a maximum current requirement
of approximately 10 A. Hence, a 20 A buck converter is used for motor supply, while a separate
buck converter is employed for 5 V servo and control electronics. Power calculations show a
maximum requirement of approximately 60 W, and therefore a 65 W adapter is selected to ensure
safe and reliable operation with sufficient headroom.
</p>
