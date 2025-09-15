📂 Folder Structure

Dashboard/ → Contains the HTML dashboard reports generated after test execution.

TestPlan/ → Contains the JMeter test plan file (.jmx).

TestResults/ → Contains the execution results in .csv format.

🚀 How to Run

Open the .jmx file located in the TestPlan/ folder using Apache JMeter.

Run the test plan in JMeter (GUI or non-GUI mode).

📑 Test Plan Details

The test plan includes two thread groups, each with HTTP Sampler requests.

Both thread groups make use of:

Assertions to validate responses.

Listeners to capture and analyze results.