An AI-powered predictive maintenance web application that monitors machine/motor sensor data and detects potential anomalies before they lead to serious failures. The system analyzes parameters such as temperature, vibration, current, voltage, and RPM using machine-learning algorithms to identify abnormal operating patterns.

The web app provides a real-time monitoring dashboard with sensor readings, anomaly status, risk levels, and alerts. It can help industries reduce unexpected downtime, maintenance costs, and equipment failures by enabling early detection and preventive maintenance.

Key Features:

📊 Real-time machine/motor monitoring
🤖 ML-based anomaly detection and prediction
🌡️ Temperature, vibration, current, voltage & RPM analysis
🚨 Early-warning alerts for abnormal conditions
📈 Historical sensor data and trend visualization
🔧 Predictive maintenance recommendations
💰 Potential reduction in downtime and maintenance costs
🔌 ESP32/IoT-based sensor data integration with backend API

Industrial Asset Intelligence Command Center — a predictive maintenance frontend prototype built for a Smart India Hackathon submission.

IRONside is the visual intelligence layer for a campus/industrial predictive-maintenance pipeline:

Physical Asset → Sensors → ESP32 Edge Node → Node.js/Express → MongoDB → Python ML → Anomaly Detection → Risk/Health Scoring → Alert → Technician Action → Feedback
This repo currently contains the frontend only (React + Vite + Tailwind), built against a mocked data layer shaped to match the backend's future REST contract, so it can be pointed at a real API later without touching component code.
