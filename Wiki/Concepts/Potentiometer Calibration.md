---
type: concept
aliases:
  - Potentiometer Calibration
  - Pot Calibration
domains:
  - Surgery Robotics
  - Robotics
tags: [dvrk, calibration, kinematics]
updated: 2026-08-30
sources: 4
---

**Potentiometer Calibration**: the process of determining the scale factor $k_P$ and offset $b_P$ of the mapping "analog voltage reading of the potentiometer → physical angle of the actuator". A potentiometer is itself a **voltage-divider resistor**: the two ends of a resistive track are connected to $V_{ref}$ and GND, a sliding contact (wiper) is mechanically attached to the rotating shaft, and the rotation angle sets the divider ratio, so the output voltage is linearly proportional to the angle. This makes it an **absolute** position sensor, at the cost of low accuracy, high noise, and **drift** as it wears and ages. Calibration solves for exactly the two coefficients in $\beta_P = k_P \times P + b_P$ ($P$ being the potentiometer reading obtained through the ADC).

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: on systems such as the [[dVRK (da Vinci Research Kit)]] that use **relative (incremental) encoders**, the encoders are highly accurate but **do not know where they are at power-up**: they only report "how many counts have been turned", and the absolute offset $b_E$ is unknown. The potentiometer is noisy but absolute, so it takes on an irreplaceable duty: **providing the absolute position at the moment of power-up to pin down the origin of the encoder counts**, i.e., $b_E = -k_E E + k_P P + b_P$. The accuracy of $b_E$ **depends directly** on $k_P, b_P$, which is why potentiometer calibration is a prerequisite for the entire kinematic chain. The second duty is **safety redundancy**: under the assumption $\beta_E \approx \beta_P$, the difference $|\beta_E - \beta_P|$ is used to monitor whether the encoder has failed (the arm might keep moving toward an unreachable position) and to trigger a shutdown.
- **Why the dVRK must be recalibrated rather than reusing factory values**: the dVRK is built from retired commercial systems. The first-generation [[da Vinci]] uses **analog** potentiometers, which need an ADC to produce digital readings; the dVRK substitutes its own electronics, and **both the ADC and the reference voltage differ from the commercial version**. The same physical angle therefore reads out as a different value of $P$, and the factory $k_P, b_P$ are simply void. In addition, the calibration values themselves drift over time, so even if they were obtainable, recalibration would still be necessary.
- **What happens if it disappears** (counterfactual): the encoder origin is wrong at every power-up → the end-effector pose computed by [[Forward Kinematics]] is systematically offset → any autonomous control that needs an "accurate end-effector pose in the camera frame" fails outright. For the quantified cost, see below: each 1° of offset error at the second joint → an additional end-effector trajectory RMSE of **3.4 ± 0.1 mm**.

## Prerequisites

- [[Forward Kinematics]] → [[Remote Center of Motion (RCM)]] → (this concept)

**Why the order cannot be reversed**: the output of potentiometer calibration is two scalars in **joint space**, but whether they are worth caring about, and what happens if they are wrong, only becomes visible when they are propagated through forward kinematics to the **end-effector pose**. Without FK first, "a 1° offset" is just a number with no consequences. RCM comes after it rather than before it because it plays a special role here: RCM is not upstream knowledge for this concept but is **used as a calibration criterion** (see below), and to understand the passage on $b_{P3}$ one must first know the "fixed point" property of the RCM.

## Variants / Lineage

- **Calibrating the scale factor $k_P$**: force a large actuator motion between two time instants and take $k_P = k_E \frac{E_{t_2}-E_{t_1}}{P_{t_2}-P_{t_1}}$. ⚠️ This formula assumes linearity, whereas real potentiometers have **inherent nonlinearity** (manufacturing errors, physical wear), so the assumption that "$k_P$ is a constant" does not necessarily hold in practice.
- **Nonlinearity correction**: Bezier / polynomial models, or building a **lookup table** (measure the output at each input angle to form the table, with linear or spline interpolation for intermediate values). Table lookup is usually faster, avoiding complex computation.
- **Calibrating the offset $b_P$**: the actuator must be placed at the zero position (where $b_P = -k_P P$). **The whole difficulty lies in "how to determine the exact zero position".** Each PSM has 7 actuators and hence 7 offsets, and their difficulty is sharply polarized:
  - **$b_{P4}$–$b_{P7}$ are easy**: use a 3D-printed/laser-cut rigid fixture to lock the four wheels that control instrument motion at the zero position.
  - **$b_{P3}$ has a solution, but it is little known**: place a point on the kinematic chain that is easy to track visually (the axis between joint 4 and joint 5, i.e., the start of the instrument wrist) at the [[Remote Center of Motion (RCM)|RCM]]. **If $b_{P3}$ is calibrated correctly, this point should not move in the image no matter how joints 1 and 2 move**. This turns the geometric property of the RCM around and uses it as a criterion. A questionnaire showed that **60% of dVRK users did not know it exists**.
  - **$b_{P1}$ / $b_{P2}$ still have no accurate calibration technique**, and they are attached to the largest links of the PSM, so their impact is the greatest. The ECM and SSM do not even have a technique for determining the zero position. **This gap is still open in the official documentation as of 2026** (see dVRK Official Documentation and Codebase).
- **Verification method**: move the arm into multiple configurations and check joint by joint whether $\beta_E \approx \beta_P$ holds everywhere.

## vs.

- **vs. [[Hand-Eye Calibration]]**: this concept finds the sensor ground truth in **joint space**, whereas hand-eye aligns the camera frame with the robot frame in **Cartesian space**. There is a precise division of labor between the two, and it is a **mathematical conclusion rather than an empirical observation**: the compensation transform corresponding to the offset $\Delta_1$ of the 1st potentiometer is a **constant** pure rotation about the base y-axis, so **a single static hand-eye calibration can absorb it** (the pose relative to the base is still wrong, but the pose relative to the camera is right); the transform corresponding to $\Delta_2$, however, **depends on the first joint angle $j_1$ and is not constant**, so static hand-eye cannot compensate for it. Intuition: an error at joint 1 makes the whole robot appear to the camera as if it had been "twisted as a whole", which can be merged into the camera↔base transform; an error at joint 2 occurs **in a coordinate frame already rotated by joint 1**, varies with configuration, and cannot be absorbed by one static transform. **It is precisely this "cannot" that constitutes the reason for on-the-fly hand-eye calibration to exist.**
- **vs. encoder calibration**: two links in the same chain, not substitutes for each other. Encoder calibration (solving for $b_E$) is the **goal**, and potentiometer calibration is its **input**.
- **vs. [[Calibration]] (ML confidence calibration)**: the two share the same name in Chinese but are technically unrelated. See the disambiguation at the top of that page.

## Related

- [[Hand-Eye Calibration]]
- [[Remote Center of Motion (RCM)]]
- [[Forward Kinematics]]
- [[dVRK (da Vinci Research Kit)]]
- [[da Vinci]]
- [[Teleoperation]] — with a human in the loop, the human can compensate for inaccuracy, which dilutes the need for calibration; once automation takes over, there is no longer anyone to absorb the error

## Appears in


## Next

- [[Hand-Eye Calibration]] — the direct downstream: this concept determines which part of the error can be handed to hand-eye and which part cannot; only the two pages together form the complete map of error attribution.
