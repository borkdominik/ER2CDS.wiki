**📖 Table of Contents**
1. [Usage](#usage)
<br />

## Usage
ER2CDS allows to integrate the existing data model of SAP S/4HANA systems. First create the ER2CDS OData service within your system.

1. Create the [CDS view entities](../tree/main/odata-service/)
2. Create the [Service Definition](../tree/main/odata-service/ZER2CDS.sdef)
3. Create a Service Binding (ZER2CDS) for the Service Definition
4. Publish the service under `/sap/opu/odata/sap/ZER2CDS`

Then the connection can be established using the VS Code command palette `ER2CDS Diagram: Add SAP System`. Follow the setup guide accordingly. To remove an existing connection execute the `ER2CDS Diagram: Remove SAP System` command.