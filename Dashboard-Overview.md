The dashboard has the first display of the data with uploading monthly file options. It is organized with key metrics for Total Water Use (MLD), Avg Stress Score & Total Population (M).

Further, it is categorized into 5 tabs: State Overview, Trends, Map View, Policy Insights & Ask Your Data

1. **State Overview**

Tries to answer the question of where the water stress most concentrated, and how it compare to AI infrastructure footprint?

1.1 **Default Bar Chart**
&nbsp;

<img width="435" height="426" alt="image" src="https://github.com/user-attachments/assets/a01c1b35-af80-47df-ab95-c811cbd0513b" />


1.2 **Default Bubble chart**
&nbsp;

<img width="438" height="429" alt="image" src="https://github.com/user-attachments/assets/6aa1b7b1-d59c-4454-95a1-5bd5d14e6ff4" />

---

2. **Trends**

Explains how total water use and efficiency evolve over time

<img width="956" height="425" alt="image" src="https://github.com/user-attachments/assets/7f784048-c388-4139-85a4-2fdb7757139b" />

<img width="936" height="405" alt="image" src="https://github.com/user-attachments/assets/e85cd881-4f3f-4892-a524-5c94719cd821" />

<img width="957" height="416" alt="image" src="https://github.com/user-attachments/assets/2b030232-aa9d-414d-9d80-3617385db149" />

---

3. **Map View**

Facilitating basic geospatial integration with Geographic clustering and stress intensity using folium.

<img width="388" height="450" alt="image" src="https://github.com/user-attachments/assets/81ac55c6-f6d0-408a-bb08-4ffc60a8989f" />

<img width="394" height="334" alt="image" src="https://github.com/user-attachments/assets/eeeb38da-7ba4-47b8-a787-1fb5feefa1f2" />
Circle size reflects relative water stress intensity per state.

---

4. **Policy Insights**

A brief summary of the analyzed data focusing on what decision-makers should prioritize in the next planning cycle.

<img width="943" height="421" alt="image" src="https://github.com/user-attachments/assets/312c887a-a311-413e-9b4e-7dfa3a0a30c7" />

---

5. **Ask Your Data**

5.1 **Basic Checks**

5.1.1 How many rows are in the dataset?
<img width="956" height="436" alt="image" src="https://github.com/user-attachments/assets/40932b6e-358d-4f1f-a696-e3356d38bef9" />

5.1.2 Show monthly trend of total water use.
<img width="938" height="394" alt="image" src="https://github.com/user-attachments/assets/1be28140-2490-47af-8d12-12efec5f907c" />

<img width="937" height="319" alt="image" src="https://github.com/user-attachments/assets/5629cdc3-be13-4ad1-8946-266f5c476648" />

---
5.2 **Interpretation Mode Tests (LLM Reasoning)**

5.2.1 Why is Arizona stressed?

<img width="939" height="262" alt="image" src="https://github.com/user-attachments/assets/6017b33c-969b-44c8-b5fd-5e2c66277a6a" />

<img width="939" height="310" alt="image" src="https://github.com/user-attachments/assets/1794841d-bb11-456d-98eb-0e6489d9e478" />

&nbsp;
5.2.2 Recommend a water policy strategy.

<img width="871" height="416" alt="image" src="https://github.com/user-attachments/assets/86aab507-5f28-417f-952d-1b986446a0cd" />

---
5.3 **Power-User Storytelling Questions (Fails)**

5.3.1 Which state could serve as a model for efficient AI growth?

<img width="915" height="410" alt="image" src="https://github.com/user-attachments/assets/de07e98a-d768-452b-be10-f65cf1587d61" />
<img width="915" height="119" alt="image" src="https://github.com/user-attachments/assets/feb8fb44-9fe7-47ac-bf3a-f4d81d6d66eb" />

Need to fine tune prompt. Defaults to Gemini chart planner for identified phrase wrongly.



