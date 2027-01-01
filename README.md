**PROJECT COOL — Cooling Optimization for Online Intelligence Labs**

We need smarter cooling rather than stopping AI.
Developed by a team of five first-year B.Sc. Data Science students at Symbiosis Skills and Professional University (SSPU), Pune, PROJECT COOL is a rule-based decision-support system designed to manage AI data center cooling requirements more efficiently and responsibly.

**The Inspiration & Problem Statement**

As Artificial Intelligence becomes part of our daily lives through social media, content, and emerging tools, the large data centers powering these systems consume substantial electricity and freshwater for continuous cooling.
We are not here to defend unchecked resource use, nor to argue that AI should be stopped. While most current research focuses on model-level optimization (making LLMs smaller to reduce compute workload), PROJECT COOL explores the problem from the infrastructure side—evaluating environmental conditions, server workload, and local water availability together to recommend sustainable cooling strategies.

**Live Demo & Pitch**

• Live Interactive Web App (Vercel): https://project-cool-two.vercel.app/

• Project Pitch Video: Embedded directly on Slide 1 of Project_COOL_ppt.pptx (download the .pptx file and click the audio/video icon on the title slide to play).

**How the Rule-Based Decision Engine Works**

The system validates and evaluates four core operating inputs—ambient temperature (°C), humidity (%), server load (%), and water stress (Low, Medium, High)—to recommend one of four cooling strategies:
**1. Recycled Water / Water-Conscious Cooling (Highest Priority):**

	• Condition: Water Stress = High
	• Logic: Overrides all other rules whenever high regional water stress is detected, prioritizing reclaimed water or low-water alternatives to eliminate freshwater depletion.
	
**2. Air Cooling:**

	• Condition: Temperature ≤ 25°C, Server Load ≤ 50%, and Water Stress ≠ High
	• Logic: Ideal for cool ambient environments and light compute workloads.
	
**3. Hybrid Cooling:**

	• Condition: Temperature between 26°C and 35°C OR Server Load between 51% and 80% (with Water Stress ≠ High)
	• Logic: Combines direct/indirect liquid cooling with air cooling for moderate heat and mid-tier server density.

**4. Immersion Cooling:**

	• Condition: Temperature > 35°C OR Server Load > 80% (with Water Stress ≠ High)
	• Logic: Submerges high-density hardware in specialized dielectric fluid to manage extreme thermal loads efficiently.

**How We Built It**

**1. Synthetic Dataset Design:**
Created a 50+ record hourly dataset simulating data center conditions (temperature, humidity, regional water stress, and server load) alongside energy and cooling demand metrics.

**2. Excel Decision Engine & Dashboard:**
Built rule-based optimization logic, pivot summaries, and an interactive dashboard in Microsoft Excel to test how different environmental scenarios trigger specific cooling methods.

**3. Interactive Web Prototype & Deployment:** 
Translated our Excel decision logic into an interactive web interface using Google AI Studio, deployed it live on Vercel, and generated a scannable QR code for instant mobile access.

**Repository Contents**:

• project_cool_simulated_starter_dataset-final.xls — Simulated time-series dataset (50+ hourly records), rule-based cooling logic, pivot summaries, and interactive Excel dashboard.

• Project_COOL_ppt.pptx / .pdf — Presentation deck detailing the research gap, system architecture, decision rules, and embedded pitch video.

• QR_Code.png — Scannable QR code linking directly to the deployed Vercel web prototype.

**Future Scope**

• Integrating live IoT environmental sensors and real-time server telemetry.

• Expanding validation using real-world data center logs.

• Modeling quantitative electricity (kWh) and water-savings estimates per cooling strategy.

**Team & Mentorship (B.Sc. Data Science — Sem I)**

• Project Mentor: Dr. Abhijeet Thakur (School of Data Science, SSPU)

• Team Members:
	
	• Pratibha Serena Cyrill
	• Navya Nair
	• Shravani Mule
	• Purvi Chhajer
	• Muskan 
