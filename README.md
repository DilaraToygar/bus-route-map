# bus-route-map

## Objective

This Python script prompts the user to input a list of bus stations (name + GPS coordinates), then generates an interactive HTML map displaying the route between them, in the given order.

The goal is to simulate a simple bus route mapping system that could be used internally by a mobility company such as BlaBlaCar.

---

## How to run the script

You can run the notebook on [Google Colab](https://colab.research.google.com/) or any local Python environment.

### On Google Colab
1. Upload the `.ipynb` notebook.
2. Run each cell step by step.
3. When prompted, input the station names, latitudes, and longitudes.
4. The map will be generated and saved as an HTML file.
5. You can download the file to visualize the route.

If needed, install `folium` using `!pip install folium`.

---

## Example output

Here's an example with real European cities used for testing:

- Toulouse
- Bordeaux
- Nantes
- Rennes
- Paris
- Brussels

These stations were mapped correctly, and the route was displayed with markers and a connected blue line.

---

## File

- `Data_Automation_Case_Study_Dilara_TOYGAR.ipynb` – main notebook with full script and tests.

---

## Extras

- Basic input validation was added (e.g. GPS range checks, error handling).
- A test route was manually added at the end to show how the script handles real stations without manual input.
- The map is saved as `bus_route_map.html`.

