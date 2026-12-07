# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

## Reg No.: 212224050045
## Date: 07.12.2026

## Aim

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems by using a problem selected from a student's third-year engineering project.

## AI Tools Required

- ChatGPT
- Gemini
- Claude AI

# EXPERIMENT OVERVIEW

In this experiment, an engineering problem from the project titled **"STM32-Based Temperature and Air Quality Monitoring System"** is selected.

The project focuses on monitoring environmental conditions using an STM32 microcontroller, LM35 temperature sensor, and MQ135 air-quality sensor. The system measures temperature and air-quality readings and displays the values on an LCD.

Different prompting techniques are applied to the same engineering problem to identify possible improvements in the monitoring system.

# EXPERIMENT PROCEDURE

## Step 1 – Select the Engineering Problem

**Project Title:** STM32-Based Temperature and Air Quality Monitoring System.

**Problem Statement:**

Monitoring temperature and air quality is important in indoor environments. Manual monitoring may not identify sudden environmental changes immediately.

The proposed system uses an STM32 microcontroller, LM35 temperature sensor, and MQ135 air-quality sensor to continuously monitor environmental conditions.

The main problem is to improve the system by introducing automatic abnormal-condition detection and an alert mechanism.

**Main Objectives:**

- Continuously monitor temperature and air-quality readings.
- Interface LM35 and MQ135 sensors with STM32.
- Process sensor data using ADC.
- Display measured values on an LCD.
- Detect abnormal readings using predefined thresholds.
- Generate alerts when selected limits are exceeded.

## Step 2 – Write the Base Prompt

**Naive Prompt:**

"How can I improve my temperature and gas monitoring system using STM32?"

**Generated Output:**

A temperature and gas monitoring system can be improved by using suitable sensors and a microcontroller. An LM35 sensor can measure temperature, while an MQ135 sensor can monitor changes in air quality.

The STM32 reads the sensor values and processes the data. An LCD displays the readings. A buzzer or LED can also be added to generate alerts when readings exceed predefined limits.

Regular sensor calibration and proper connections can improve system performance.

## Step 3 – Apply Different Prompting Techniques

### Technique 1 – Straightforward Prompting

**Prompt:**

"Suggest a method to improve an STM32-based temperature and air-quality monitoring system using LM35 and MQ135 sensors. Explain the major steps involved in sensor interfacing, data processing, and alert generation."

**Generated Output:**

1. **Sensor Interfacing:** Connect the LM35 and MQ135 outputs to suitable STM32 ADC input pins.
2. **Data Acquisition:** Configure the STM32 ADC to read analog signals.
3. **Data Processing:** Convert the LM35 output into temperature and process MQ135 readings.
4. **Threshold Comparison:** Compare sensor readings with predefined limits.
5. **Alert Generation:** Activate a buzzer or LED when a threshold is exceeded.
6. **Display:** Show readings and warning messages on the LCD.

This method provides continuous monitoring and helps identify abnormal environmental conditions.

### Technique 2 – Role-Based Prompting

**Prompt:**

"Act as an embedded systems engineer. Suggest an improved design for an STM32-based temperature and air-quality monitoring system using an LM35 sensor, MQ135 sensor, and LCD. Explain the hardware interfacing, software implementation, and alert mechanism."

**Generated Output:**

An improved monitoring system can be designed using sensor interfacing, ADC-based data acquisition, and threshold monitoring.

**Proposed System Architecture:**

- **Sensor Layer:** LM35 measures temperature, while MQ135 detects changes in surrounding air quality.
- **Controller Layer:** STM32 reads sensor outputs through ADC channels.
- **Processing Layer:** The microcontroller converts and processes sensor readings.
- **Display Layer:** An LCD displays the measured values.
- **Alert Layer:** A buzzer or LED provides a warning when readings cross selected limits.

**Suggested Technologies:**

STM32, LM35, MQ135, ADC, LCD, STM32CubeIDE, and Embedded C.

### Technique 3 – Context-Based Prompting

**Prompt:**

"I am developing a third-year EEE project using an STM32 microcontroller, LM35 temperature sensor, MQ135 air-quality sensor, and LCD display.

The current system measures and displays temperature and air-quality readings. However, it does not provide an automatic warning when abnormal environmental conditions occur.

Suggest a suitable solution using the existing components. Explain the system workflow, threshold detection method, benefits, and challenges."

**Generated Output:**

The proposed improvement is to introduce automatic threshold-based monitoring.

The LM35 measures surrounding temperature and sends an analog signal to the STM32. The MQ135 provides an analog output that changes according to surrounding air conditions.

The STM32 reads both signals using its ADC channels and processes the sensor values. The readings are compared with predefined threshold values.

If the temperature or calibrated air-quality indicator exceeds the selected limit, the controller activates a warning message and a buzzer or LED.

**Expected Benefits:**

- Continuous environmental monitoring.
- Early identification of abnormal readings.
- Reduced need for manual monitoring.
- Improved user awareness through alerts.

**Challenges:**

- Sensor readings may fluctuate.
- MQ135 requires suitable calibration.
- Electrical noise may affect measurements.
- Threshold values must be selected carefully.

### Technique 4 – Constraint-Based Prompting

**Prompt:**

"Suggest improvements for my STM32-based temperature and air-quality monitoring project under the following constraints:

- Use existing LM35 and MQ135 sensors.
- Use STM32 ADC for sensor data acquisition.
- Avoid expensive additional components.
- Include a threshold-based alert mechanism.
- Display readings on the existing LCD.
- Keep the circuit and program simple.
- Explain implementation steps and limitations."

**Generated Output:**

The existing monitoring system can be improved without major hardware changes.

**Implementation Steps:**

1. Connect LM35 and MQ135 outputs to suitable STM32 ADC pins.
2. Configure the ADC to collect sensor readings.
3. Convert the LM35 output into temperature.
4. Apply suitable calibration to interpret MQ135 readings.
5. Compare the processed values with predefined limits.
6. Display readings and system status on the LCD.
7. Activate an LED or buzzer when a threshold is exceeded.

Multiple sensor readings can be averaged to reduce fluctuations.

**Limitations:**

- Sensor accuracy depends on calibration.
- MQ135 readings are affected by environmental conditions.
- Incorrect threshold selection may generate unnecessary alerts.
- ADC input voltage must remain within STM32 operating limits.

## Step 4 – Run Experiments with ChatGPT

The naive prompt and four improved prompts were submitted to ChatGPT using the same engineering project scenario.

The generated responses were recorded and compared to understand how different prompting techniques influence the quality of engineering solutions.

The same prompts can also be submitted to Gemini and Claude AI for cross-platform comparison.

## Step 5 – Evaluate Responses

| Evaluation Criteria | Description |
|---|---|
| Quality | Overall usefulness of the proposed solution |
| Accuracy | Technical correctness of the response |
| Depth | Level of technical details provided |
| Clarity | Ease of understanding the solution |
| Feasibility | Practical possibility of implementation |

# COMPARISON TABLE

| Prompt Type | Quality | Accuracy | Depth | Clarity |
|---|---|---|---|---|
| Naive Prompt | Moderate | Good | Low | Good |
| Straightforward | Good | Good | Moderate | Excellent |
| Role-Based | Very Good | Very Good | Excellent | Good |
| Context-Based | Excellent | Very Good | Excellent | Excellent |
| Constraint-Based | Very Good | Excellent | Very Good | Excellent |

# ANALYSIS AND OBSERVATIONS

1. **Naive Prompt:** Generated general suggestions but lacked detailed implementation steps.
2. **Straightforward Prompt:** Provided a clear sequence of steps for sensor interfacing, ADC configuration, and alert generation.
3. **Role-Based Prompt:** Generated a technical solution by assigning the AI the role of an embedded systems engineer.
4. **Context-Based Prompt:** Produced relevant suggestions by explaining the actual project components and engineering problem.
5. **Constraint-Based Prompt:** Generated practical solutions by considering available hardware, project cost, and implementation limitations.

Overall, improved prompts generated more relevant and structured responses than the naive prompt.

# FINAL SELECTED PROMPTING TECHNIQUE

**Selected Technique: Context-Based Prompting**

Context-based prompting was selected because it provides information about the existing project, hardware components, and specific engineering problem.

It helps the AI generate solutions that are closely related to actual project requirements instead of providing only general suggestions.

# REFINED / FINAL PROMPT

"Act as an embedded systems engineer and suggest an improved design for my STM32-based temperature and air-quality monitoring system.

The project uses an STM32 microcontroller, LM35 temperature sensor, MQ135 air-quality sensor, and LCD display. The current system measures and displays sensor readings.

I want to improve the system by adding automatic abnormal-condition detection and an alert mechanism.

Explain the complete implementation process, including sensor interfacing, ADC configuration, data acquisition, sensor calibration, threshold comparison, alert generation, and LCD display.

Suggest simple and affordable improvements using the existing hardware. Also explain possible implementation challenges and testing methods. Keep the solution suitable for a third-year EEE student."

# ENGINEERING VALIDATION

The proposed improvements can be verified using the following methods:

- **Temperature Measurement:** Compare LM35 readings with a reference thermometer.
- **Air-Quality Monitoring:** Allow the MQ135 sensor to warm up and calibrate it appropriately.
- **ADC Verification:** Check whether STM32 ADC readings correspond to applied sensor voltages.
- **LCD Testing:** Verify that displayed values match processed sensor readings.
- **Alert Testing:** Check whether the buzzer or LED activates when the selected threshold is crossed.
- **System Testing:** Operate the complete system under different environmental conditions.

The MQ135 provides a broad response to several gases. Its raw ADC output should not be treated as an accurate concentration of a specific gas without suitable calibration.

The proposed improvements must be implemented and tested on actual hardware before claiming successful performance.

# CONCLUSION

Different prompting techniques were applied to the engineering problem of improving an STM32-based temperature and air-quality monitoring system.

The experiment demonstrated that simple prompts generally produce basic suggestions, whereas role-based, context-based, and constraint-based prompts generate more detailed and practical engineering solutions.

Context-based prompting provided a suitable approach because it considered the actual hardware components, project requirements, and expected system improvements.

Thus, selecting an appropriate prompting technique improves the relevance, clarity, technical depth, and practical usefulness of AI-generated engineering solutions.

# OUTPUT

The same engineering problem was given to ChatGPT using different prompting techniques. The generated responses were recorded and evaluated based on quality, accuracy, depth, clarity, and feasibility.

# RESULT

The prompts for the selected engineering problem were successfully executed and evaluated using different prompting techniques. Context-based prompting was identified as a suitable technique for generating project-specific engineering solutions.
