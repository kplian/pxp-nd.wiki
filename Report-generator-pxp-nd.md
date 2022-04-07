# Report generator pxp-nd

All files are located at:

https://github.com/kplian/pxp-nd/tree/main/packages/core/src/lib/reports

![image](https://user-images.githubusercontent.com/82528422/162217932-a7b1ad22-c05a-4a0d-bcf1-cfb8e4ebcfa2.png)

1. This file contains the necessary functions to generate the report, extract the information from the database
data, generate titles and headers, generate and extract filters. It also contains the functions for
consult information of the groups of reports and of each report.
2. File that contains common functions that will or will be used in different files.
3. File that contains functions to generate reports in a table in PDF format.
4. Routes file, contains the necessary endpoints that allow generating the reports.
5. File that contains functions to generate reports in a table in XLSX format.

**Note:** The **Report** and **ReportGroup** entities are part of the reports, they are located in _@pxp-nd/common_.

**Tables:** The report generator depends on the _**tpar_report**_ and _**tpar_report_group**_ tables.

**tpar_report_group:**

![image](https://user-images.githubusercontent.com/82528422/162221051-81ca8532-7cb5-44ec-b4fc-59f03d5efb00.png)

| table  | Description|
| ------------- | ------------- |
| **title**  | Descriptive title of the report group|
| **allow_roles** | Array containing the ids of the allowed roles  |
| **active**  | Flag to activate or not the group of reports |


**tpar_report_group:**

![image](https://user-images.githubusercontent.com/82528422/162223197-8586e6c6-ac4c-474b-87d9-48cec03c48d9.png)

| table  | Description|
| ------------- | ------------- |
| **name**  | Descriptive name of the report group|
| **query** | Raw query that returns the report data |
| **allow_roles**  | Array containing the ids of the allowed roles |
| **detail_query**  | Raw query that returns the detail data of a report |
| **template**  | HTML template to generate the report |
| **filters** | Configuration object to generate the filter form  |
| **config**  | Configuration object to generate the report grid |
| **order**  | Report number order |
| **report_group_id** | Primary key of the group to which the report belongs  |
| **active**  | Flag to activate or not the report |

**Important:** The component used to generate the grid in the **frontend** and the configuration objects in the
tables are strictly oriented to the **PxpForm** component.

# PXP-UI

All files are located at:

https://github.com/kplian/pxp-ui (_Missing specify current location_)

![image](https://user-images.githubusercontent.com/82528422/162229044-f5a6c29a-02a1-416c-a4c5-dcb0a223ed1e.png)

1. Component that generates the list of groups and Reports.

![image](https://user-images.githubusercontent.com/82528422/162229506-539db0b7-a106-4c9c-8eda-8028f0d248f4.png)

2. Component that shows and hides the filter form.

![image](https://user-images.githubusercontent.com/82528422/162229736-a3570362-eed4-44e9-9064-7595aeb3cfcd.png)

3. Main container, which groups the components to generate the desktop and mobile view for the
reports.

![image](https://user-images.githubusercontent.com/82528422/162229976-bd4cd909-0096-4b4e-bffc-24502fac2e05.png)

Desktop View

![image](https://user-images.githubusercontent.com/82528422/162230097-b2baa922-5061-4653-a841-cc2c20696f8a.png)

View on a mobile device

4. Shows the report list of each group.

![image](https://user-images.githubusercontent.com/82528422/162230430-8316145f-673a-4a4d-8093-4172dfb1fd8b.png)

5. Component that allows managing a master detail view.
6. Component that generates a table to display the data of each report.

![image](https://user-images.githubusercontent.com/82528422/162230724-34d8392b-27b6-457c-93a6-3ef1a827425f.png)

7. Main component that allows changing the type of report view to be generated. (Grid,
Graphic, Html, etc). Currently only the type Grid is available.

# Use in a PXP-ND project

1. Install the **@pxp-nd/common** dependency.
2.In the **App.ts** file it is necessary to define the Report and ReportGroup entities from **@pxp-nd/common**

![image](https://user-images.githubusercontent.com/82528422/162231722-60b4d0a5-f267-41f3-9758-e4a51d0bb9e7.png)

![image](https://user-images.githubusercontent.com/82528422/162231850-8d979704-47d1-45d1-b97e-a97b7dc75301.png)

3. In the **config.ts** file activate the reports flag, this enables the necessary routes:

![image](https://user-images.githubusercontent.com/82528422/162232102-c74a7ffa-52f6-43c3-bf9c-027baf6bb443.png)

It is important to also have the entities declared this configuration, you can import all the
entities or only **Report** and **ReportGroup**:

![image](https://user-images.githubusercontent.com/82528422/162232298-641f13d0-f188-4308-85ee-a3ccdcea99f6.png)

![image](https://user-images.githubusercontent.com/82528422/162232482-0e9c505b-72aa-44ac-ad49-6a3f097312c2.png)


4. Declare the entities (**Report, ReportGroup**) in the file connection configuration **ormconfig.js**

![image](https://user-images.githubusercontent.com/82528422/162232835-13604174-0bce-48a4-8160-201e62627068.png)

![image](https://user-images.githubusercontent.com/82528422/162232913-22f9a9cc-f72e-4b9d-ad27-0e4567f4751d.png)

**Note:** If your project requires it, you only need to define the **Report** and **ReportGroup** entities.

_entites: { Report, ReportGroup },_

**# Usage in the current PXP-UI version:**

1. Install the **@pxp-ui/common** dependency
2. It is necessary to create a page or view, which will act as the container for the reports.
3. In the page created above, import the **Reports** component from **@pxp-ui/common**

![image](https://user-images.githubusercontent.com/82528422/162234136-fbba9e14-410c-4790-af30-051362f5a0f3.png)

4. Finally you can use in component is your view

![image](https://user-images.githubusercontent.com/82528422/162234321-7a84abe7-3208-46e3-9b40-8ff1522283da.png) 

This should generate a view similar to the following:

![image](https://user-images.githubusercontent.com/82528422/162234485-3b9e150a-f5e4-4ea1-b639-dab85220c0c6.png)