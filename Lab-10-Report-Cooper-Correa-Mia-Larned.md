Introduction:  

The goal of this lab was to develop software that efficiently searches and analyzes water quality data using Python. In Part 1, we mapped unique monitoring station locations from the “station.csv” database. Part 2 involved plotting time-series data for selected water quality characteristics from “narrowresult.csv.” Finally, Part 3 combined these elements into a Streamlit app that allows users to upload data, filter by contaminant, date, and value range, and view both a map and trend plots. The use of AI throughout the lab significantly accelerated the development process, reduced errors, and provided us with valuable insights for coding best practices. This lab emphasized not only the practical use of Python for data analysis but also highlighted the potential of AI to enhance productivity and creativity in software development. 

Materials:  

One computer that can run Python, Streamlit, and Github 

Procedure:

1. Using pandas Pythin library to access a .csv file downloaded from USGS.

- Download and understand the file "station.csv". Open the file using Microsoft Excel, examine its contents, and take notes of headers and info.

- Use ChatGPT Plus to ask for a Python function that can accesses the database, filter the name of water quality measurement sites, and display the location of information for all sites without repetition.

- Use ChatGPT Plus to then create a map that pinpoints the location of every station in the database. When asking ChatGPT to do these things, make sure to do it in a simplistic fashion while also being courteous. 

2. Accessing different databases containing info on the results of the water quality tests.

- Download and understand the file "narrowresult.csv". Open the file using Microsoft Excel, examine its contents, and take notes of headers and info.

- Use ChatGPT Plus to ask for a Python function that can accesses the database, filter for a desired water quality characteristic, and plots the results. Make sure the function shows each site as a different line with a different color, where the Y-axis represents measured values and the X-axis represents time. 

- Use ChatGPT to modify the code so that two characteristics of data can be retrieved at the same time. Remember the recommendation regarding AI use in Part 1.

3. Developing a Streamlit app where the user can upload and use the databases from parts 1 and 2.

- Open GitHub, go to streamlit.io in another tab, click the Free link in the top right corner of the site, sign in using GitHub, authorize Streamlit, verify your email, authorize Streamlit again, and finish with setting up your account.

- Go back to GitHub, create a new public repository, create a new file named "streamlit_app.py, commit the changes. In Streamlit, click "Create App" in the top right corner, select "Deploy a public app from Github", type the name of the repository created for your app in the repository field, choose the main branch, select the file just created as the "Main file path", change the URL to something easy to remember using the App Url field, click "Deploy" and make sure the URL has the correct name.

- Click the edit button and wait for the GitHub Codespaces environment to be created. Use ChatGPT Plus to generate an app for Streamlit using the databases from the previous two parts. The Streamlit app must be able to search for a contaminant in the databases. Once a
contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown.

- Debug the code using ChatGPT for help, make sure you install the correct libraries. 

- Once the app is created and tested, add a file named "requirements.txt" to the repository. Type each library in a separate line, save, and commit the file.

Test Results: 

1. In Part 1 of our lab, we were responsible for generating a Python function that accessed the water quality database, "station.csv," filtered for unique site names, and displayed their location information without duplication. We then created a map that visualized the location of each station in the database.  

**Table 1: LLM AI Prompt for Part 1**  

| | |  

|----------|----------|  

|**Goal**|Generate a Python function to retrieve unique site names and locations, then create a map showing all station locations.|  

|**Model**|ChatGPT Plus (embedded with GPT-4o, GPT-4.5, o3, o4-mini, o4-mini-high)| 

|**Prompt**|Hi ChatGPT! Please generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. Please also create a map that pinpoints the location of every station in the database. Thanks!|  

**Table 2: LLM AI Prompt for Part 1**  

| | |  

|----------|----------|  

|**Goal**|ChatGPT created the map prompted for, code having Python create the map was required.|  

|**Model**|ChatGPT Plus (embedded with GPT-4o, GPT-4.5, o3, o4-mini, o4-mini-high)|  

|**Prompt**|The map is great, however, I also need the python code to run the map. Thanks!|  

~~~  

First Cell: pip install folium Second Cell: import pandas as pd import folium def get_unique_water_quality_sites(file_path): """Access the water quality database, filter for measurement site names, and return unique location information. Parameters: file_path (str): Path to the CSV file containing station data. Returns: pandas.DataFrame: Unique rows with water quality site name and location info. """ # Load the CSV file df = pd.read_csv(file_path) # Select relevant columns site_info = df[[ "MonitoringLocationIdentifier", "MonitoringLocationName", "MonitoringLocationTypeName", "MonitoringLocationDescriptionText", "LatitudeMeasure", "LongitudeMeasure" ]] # Drop duplicates unique_sites = site_info.drop_duplicates() # Drop rows missing coordinate data unique_sites = unique_sites.dropna(subset=["LatitudeMeasure", "LongitudeMeasure"]) return unique_sites def create_site_map(sites_df, output_file="water_quality_sites_map.html"): """ Create an interactive map of water quality measurement sites. Parameters: sites_df (pd.DataFrame): DataFrame with site names and location data. output_file (str): Name of the HTML file to save the map. """ # Calculate center of the map map_center = [sites_df["LatitudeMeasure"].mean(), sites_df["LongitudeMeasure"].mean()] site_map = folium.Map(location=map_center, zoom_start=7) # Add markers for each site for _, row in sites_df.iterrows(): folium.Marker( location=[row["LatitudeMeasure"], row["LongitudeMeasure"]], popup=f"{row['MonitoringLocationName']} ({row['MonitoringLocationIdentifier']})", tooltip=row["MonitoringLocationTypeName"] ).add_to(site_map) # Save map as HTML site_map.save(output_file) print(f"Map has been saved to: {output_file}") file_path = "station.csv" sites = get_unique_water_quality_sites(file_path) create_site_map(sites) Third Cell: file_path = "station.csv" sites = get_unique_water  

~~~ 

_The above code was developed based on the prompts provided to ChatGPT for Part 1._

![Map Output](https://github.com/CooperCoolrea/Lab-10-App/blob/61cfa801e2a4943b277896c4b4ef1dc1a6776c0d/LAB%2010%201.jpg?raw=true)

_The above image illustrated the map that our Python code produced._ 

In Part 2 of our lab, we were tasked with generating a Python function that accessed the database, "narrowresult.csv," filtered for a specific water quality characteristic, and plotted the data over time. Each monitoring site was to be represented as a separate line with a distinct color. We then had to modify the code to allow for the selection and visualization of two characteristics simultaneously.  

**Table 3: LLM AI Prompt for Part 2** 

 | | |  

|----------|----------|  

|**Goal**|Generate a Python function to filter and plot a water quality characteristic over time by site, then modify it to allow plotting two characteristics simultaneously.|  

|**Model**|ChatGPT Plus (embedded with GPT-4o, GPT-4.5, o3, o4-mini, o4-mini-high)|  

|**Prompt**|Hi ChatGPT! Please generate a Python function that accesses the database, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time. Please also modify the code such that you can ask for two characteristics at the same time. Thanks!|  

**Table 4: LLM AI Prompt for Part 2**  

| | |  

|----------|----------|  

|**Goal**|Make the plot more representative of the data and easier to understand|  

|**Model**|ChatGPT Plus (embedded with GPT-4o, GPT-4.5, o3, o4-mini, o4-mini-high)|  

|**Prompt**|Hi ChatGPT! Could you change the code to make the plots show better relationships and easier to understand? Thanks!|  

~~~  

import pandas as pd import matplotlib.pyplot as plt def plot_water_quality_characteristics(file_path, characteristic1, characteristic2): """ Filters for two desired water quality characteristics and plots results with each site as a separate line and dates sorted to show trends clearly. Parameters: file_path (str): Path to the narrowresult.csv data file. characteristic1 (str): First characteristic to filter (e.g., "pH"). characteristic2 (str): Second characteristic to filter (e.g., "Dissolved oxygen"). """ # Load dataset df = pd.read_csv(file_path) # Convert date and value columns df['ActivityStartDate'] = pd.to_datetime(df['ActivityStartDate'], errors='coerce') df['ResultMeasureValue'] = pd.to_numeric(df['ResultMeasureValue'], errors='coerce') # Filter for the two characteristics filtered_df = df[df['CharacteristicName'].isin([characteristic1, characteristic2])] for characteristic in [characteristic1, characteristic2]: plt.figure(figsize=(12, 6)) char_df = filtered_df[filtered_df['CharacteristicName'] == characteristic] # Group by site and plot each line for site, site_df in char_df.groupby("MonitoringLocationIdentifier"): # Drop NaNs and sort by date to avoid jumping lines site_df = site_df.dropna(subset=['ActivityStartDate', 'ResultMeasureValue']) site_df = site_df.sort_values('ActivityStartDate') if not site_df.empty: plt.plot(site_df['ActivityStartDate'], site_df['ResultMeasureValue'], label=site, marker='o', linestyle='-') plt.title(f"{characteristic} Over Time by Site") plt.xlabel("Date") plt.ylabel("Measured Value") plt.legend(title="Site", bbox_to_anchor=(1.05, 1), loc='upper left') plt.tight_layout() plt.grid(True) plt.show() Example usage: plot_water_quality_characteristics("narrowresult.csv", "pH", "Dissolved oxygen (DO)")  

~~~   

_The above code was developed based on the prompts provided to ChatGPT for Part 2._ 

![Map Output 2](https://github.com/CooperCoolrea/Lab-10-App/blob/61cfa801e2a4943b277896c4b4ef1dc1a6776c0d/LAB%2010%202.jpg?raw=true)

_The above image shows the plots that our Python code developed after a few conversations with ChatGPT._ 

In Part 3 of our lab, we needed to develop a Streamlit web application that allowed users to upload the two water quality databases from Parts 1 and 2, search for a specific contaminant, and filter the data by value ranges and timeframes. The app also needed to update a map to display only the stations where the contaminant was detected within the selected criteria and also generated a trend plot over time for the contaminant at those locations. We set up the Streamlit environment via GitHub, deployed the app on Streamlit Community Cloud, and included a requirements.txt file to manage necessary Python libraries.  

**Table 5: LLM AI Prompt for Part 3**  

| | | 

 |----------|----------|  

|**Goal**|Develop a Streamlit app to upload both databases, search for a contaminant, filter by value and date range, update a map of affected stations, and display a time-based trend plot.|  

|**Model**|ChatGPT Plus (embedded with GPT-4o, GPT-4.5, o3, o4-mini, o4-mini-high)|  

|**Prompt**|Hi ChatGPT! Please help me generate an app in Streamlit that allows the user to search for a contaminant in the databases. Once a contaminant has been selected they should be able to define the range of values and dates that they want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown. Thanks!| 

 ~~~ 

 import streamlit as st import pandas as pd import folium from folium.plugins import MarkerCluster import matplotlib.pyplot as plt from io import StringIO from streamlit_folium import st_folium st.set_page_config(layout="wide") st.title("Water Quality Explorer") Upload station and result files station_file = st.file_uploader("Upload Station Database (e.g., station.csv)", type="csv") result_file = st.file_uploader("Upload Result Database (e.g., narrowresult.csv)", type="csv") if station_file and result_file: station_df = pd.read_csv(station_file) result_df = pd.read_csv(result_file) # Clean and prepare data result_df['ActivityStartDate'] = pd.to_datetime(result_df['ActivityStartDate'], errors='coerce') result_df['ResultMeasureValue'] = pd.to_numeric(result_df['ResultMeasureValue'], errors='coerce') # Get list of contaminants contaminants = sorted(result_df['CharacteristicName'].dropna().unique()) # Contaminant selection selected_contaminant = st.selectbox("Select a contaminant to display", contaminants) # Filter for selected contaminant filtered_df = result_df[result_df['CharacteristicName'] == selected_contaminant].dropna( subset=["ResultMeasureValue", "ActivityStartDate", "MonitoringLocationIdentifier"] ) # Value range selector min_val, max_val = float(filtered_df['ResultMeasureValue'].min()), float(filtered_df['ResultMeasureValue'].max()) value_range = st.slider("Select value range", min_value=min_val, max_value=max_val, value=(min_val, max_val)) # Date range selector min_date, max_date = filtered_df['ActivityStartDate'].min(), filtered_df['ActivityStartDate'].max() date_range = st.date_input("Select date range", value=(min_date, max_date)) # Filter by range mask = ( (filtered_df['ResultMeasureValue'] >= value_range[0]) & (filtered_df['ResultMeasureValue'] <= value_range[1]) & (filtered_df['ActivityStartDate'] >= pd.to_datetime(date_range[0])) & (filtered_df['ActivityStartDate'] <= pd.to_datetime(date_range[1])) ) filtered_df = filtered_df[mask] # Get qualifying station IDs qualifying_sites = filtered_df['MonitoringLocationIdentifier'].unique() site_df = station_df[station_df['MonitoringLocationIdentifier'].isin(qualifying_sites)].dropna( subset=["LatitudeMeasure", "LongitudeMeasure"] ) # ---------------- Map Plot ---------------- st.subheader("Map of Stations with Contaminant in Selected Range and Time Frame") m = folium.Map(location=[site_df["LatitudeMeasure"].mean(), site_df["LongitudeMeasure"].mean()], zoom_start=7) marker_cluster = MarkerCluster().add_to(m) for _, row in site_df.iterrows(): folium.Marker( location=[row["LatitudeMeasure"], row["LongitudeMeasure"]], popup=f"{row['MonitoringLocationName']} ({row['MonitoringLocationIdentifier']})", tooltip=row["MonitoringLocationTypeName"] ).add_to(marker_cluster) st_data = st_folium(m, width=700, height=500) # ---------------- Trend Plot ---------------- st.subheader(f"Trend of {selected_contaminant} Over Time at Selected Sites") fig, ax = plt.subplots(figsize=(12, 6)) for site, site_data in filtered_df.groupby("MonitoringLocationIdentifier"): site_data = site_data.sort_values("ActivityStartDate") ax.plot(site_data['ActivityStartDate'], site_data['ResultMeasureValue'], label=site, marker='o', linestyle='-') ax.set_title(f"{selected_contaminant} Over Time by Site") ax.set_xlabel("Date") ax.set_ylabel("Measured Value") ax.legend(title="Site", bbox_to_anchor=(1.05, 1), loc='upper left') ax.grid(True) st.pyplot(fig)  

~~~  

_The above code was developed based on the prompts provided to ChatGPT for Part 3._ 

 ![Map Output 3](https://github.com/CooperCoolrea/Lab-10-App/blob/61cfa801e2a4943b277896c4b4ef1dc1a6776c0d/LAB%2010%203.jpg?raw=true)

_The above image shows the coding within GitHub and the screen of our Streamlit application._ 


Discussion: 

Throughout this lab, we gained valuable insights into data manipulation, visualization, and web app development. By working with the water quality databases, we learned to filter and analyze data using Python libraries such as Pandas and Folium, and successfully visualized water quality sites and contaminants. In particular, we explored how to plot trends over time, filter specific characteristics, and generate interactive maps for better analysis and decision-making. 

Each lab part progressively built on the last, culminating in an interactive web app that allows users to investigate contaminants across sites and time. The LLM-assisted workflow significantly reduced development time and helped translate conceptual goals into working code. While LLMs provided reliable outputs, human oversight remained essential to test, refine, and integrate the code effectively. 

Interestingly, we also discovered that a polite and clear approach when interacting with ChatGPT yields more effective and accurate results. In our experience, addressing the AI with clear, courteous instructions led to smoother interactions and more relevant code suggestions, which significantly improved the outcome of our tasks. This insight can be extended to other AI-driven tools, highlighting the importance of communication when working with AI assistants. 

By the end of the lab, we had developed an interactive web application that allowed users to explore water quality data based on specific criteria, demonstrating the power of AI in simplifying complex tasks and improving the overall workflow. Our outcome highlights how AI tools can support data-driven decision-making in environmental engineering. 

 
Conclusion:  

In this lab, we successfully utilized AI to enhance the efficiency of our data processing and visualization tasks. Using tools such as pandas, folium, and Streamlit, we created a system to filter and visualize environmental data efficiently. The integration of LLMs like ChatGPT streamlined code generation and problem-solving, allowing us to focus on refining functionality and user experience. Ultimately, the project demonstrated the value of combining AI tools with traditional programming techniques to tackle real-world data analysis challenges in environmental engineering. 
