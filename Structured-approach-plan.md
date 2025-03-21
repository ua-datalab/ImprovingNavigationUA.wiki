
<img src="https://images.unsplash.com/photo-1509576931792-214960705f8a?q=80&w=1973&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Sebastian Hietsch](https://unsplash.com/@s_hietsch). Unsplash.com)

Here's a structured approach to the U of A Navigation & Accessibility capstone project:

1. Custom Web app that inserts Java script button on an open street map or Google map of campus
1. It takes the location of where you are and makes the map contextual to your position
1. You can take a few photos around you and it can try and identify the building. The data can be trained with local campus photos or use Google https://stackoverflow.com/questions/7253268/google-maps-street-view-static-image and validate which building you are at/near (to avoid GPS issues)
1. Ask the person where they want to go from a list of campus buildings, or if it is not on campus, it can get names from the map image and present them with options
1. It then calculates the distance and prepares a route using Google and also validates it with `pgroute` if feasible
1. Check the status of street/sidewalk from https://sidewalk-chicago.cs.washington.edu/api or something along the lines and gives them assessment of what the situation will be i.e. broken sidewalk near building BSRL south entrance.
1. They can hand over the actual navigation to the google app

**Stack OverflowStack Overflow** 
[Google Maps - Street View Static Image](https://stackoverflow.com/questions/7253268/google-maps-street-view-static-image)

Is there a way to insert an address into a link and have it bring up the street view?

For instance:
`
<img src="http://maps.google.com/?q=ADDRESSHERE&view=streetview" />
`
<!--
This gives Multimodal LLM exposure and validation of results/API calls to systems. They can also think of agents i.e. look up classroom schedules and estimate traffic, campus events calendar on the mall, weather
We give them a clear scenario of campus i.e. you are at the student union and need to go to Gould Simpson or something of that sort. They can take additional photos etc to improve the detection
-->




<!-- 

HOLD This

### 1. **Accessible Mobile Navigation**
- **Framework Selection**: Use React Native/Flutter for cross-platform development with accessibility-first design.
- **Key Features**:
  - Voice-guided navigation with adjustable speed/pitch
  - Haptic feedback for critical turns/obstacles
  - High-contrast UI with dynamic text sizing
  - Integration with platform accessibility services (VoiceOver/TalkBack)
### 2. **pgRouting Graph Construction**
- **Data Pipeline**:
  ```mermaid
  graph LR
    A[CAD/GIS Data] - - > B(Data Cleaning)
    B - - > C[PostGIS Import]
    C - - > D[Topology Creation]
    D - - > E[Cost Analysis]
    E - - > F[Validation]
  ```
- **Critical Layers**:
  | Layer Type | Attributes Required |
  |------------|---------------------|
  | Pathways   | Surface type, slope, width |
  | Entrances  | ADA compliance, door type |
  | Rooms      | Floor level, room number |
- **Validation**: Use `pgr_dijkstra` to test sample routes with known good paths.
### 3. Natural Language → SQL Conversion
- **Architecture**:
  ```python
  # Example intent parsing
  def parse_query(user_input):
      nlp = spacy.load("en_core_web_sm")
      doc = nlp(user_input)
      return {
          "algorithm": "pgr_dijkstra" if "shortest" in user_input else "pgr_astar",
          "constraints": extract_accessibility_constraints(doc)
      }
  ```
- **Training Data**: Create domain-specific phrases for routing needs:
  - "Wheelchair-friendly path to 3rd floor lab"
  - "Well-lit route avoiding stairs"
### 4. Route → Natural Language
- **Translation Rules**:
  ```json
  {
    "turn_type": {
      "sharp_left": "Turn sharply left after 15 meters",
      "elevator": "Take elevator to level 3"
    },
    "hazards": {
      "narrow_path": "Caution: Path narrows to 0.9 meters ahead"
    }
  }
  ```
### Implementation Phases
1. **Phase 1 (Data)**: 4-6 weeks
   - Convert CAD floor plans to GeoJSON
   - Build initial pgRouting network
   - Collect accessibility metadata
2. **Phase 2 (Core)**: 8-10 weeks
   - Develop NLP middleware
   - Implement routing engine
   - Create basic mobile UI
3. **Phase 3 (Refinement)**: 4 weeks
   - User testing with disability groups
   - Add multilingual support
   - Implement offline caching
### Tools & Libraries
- **Spatial Analysis**: PostGIS 3.3+, QGIS
- **Accessibility**: axe-core (for UI), react-native-accessibility
- **Testing**: Wheelchair simulator tools, screen reader emulators
-->

***

Created: 03/21/2025 Carlos Lizárraga.

Updated: 03/21/2025 Carlos Lizárraga.

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)

