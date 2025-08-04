# Stop Sign Behavior Annotation Protocol

## 1. Instructions for Annotators

1. **Watch the Clip**  
   - View each video in its entirety to grasp the overall scene.  
   - Use pause, rewind, and frame-by-frame controls when you see a stop sign or intersection.  

2. **Identify Scene Type**  
   - Tag as `intersection` if the footage shows a junction with cross streets.  
   - Tag as `stop_sign` for standalone stop-sign scenarios.  

3. **Mark Stop Sign and Road Markings**  
   - Note the frame when the stop sign first appears fully in view.  
   - Note the frame when the vehicle’s front bumper crosses the painted stop line.  
   - If the stop line is missing or hidden, use the moment the signpost aligns with the vehicle’s center.  

4. **Classify Vehicle Behavior**  
   - **Complete Stop**: Vehicle comes to a full halt (no wheel motion) for at least 1 second at or before the stop line.  
   - **Rolling Stop**: Vehicle slows but never fully stops (pause under 1 second) as it crosses the line.  
   - **No Stop**: Vehicle maintains speed through the stop sign, with no visible pause.  

5. **Additional Context Tags**  
   - `pedestrian_present`: Someone is in or entering the crosswalk.  
   - `yields_to_adjacent`: The vehicle waits for traffic on the side street.  
   - `proceeds_over_adjacent`: The vehicle moves ahead before side-street traffic.  
   - `light_green` / `light_yellow` / `light_red`: Color of any visible traffic light at the stop sign frame.  
   - `right_stop_sign`, `left_stop_sign`, etc.: When multiple stop signs appear, label each with its relative location.  
   - `lead_vehicle_brake`: Brake lights of the car ahead come on before the stop.  
   - `sidewalk_pedestrian`: Pedestrian present on the curbside (e.g., in a parking lot scenario).  
   - `sign_obscured`: Stop sign is partially blocked from view.  
   - `line_obscured`: Painted stop line is not visible.  
   - `view_blocked`: Another vehicle blocks the camera’s view of the stop behavior.  

6. **Quality Control**  
   - Each clip is reviewed by two annotators independently.  
   - For any uncertainty, add a confidence level: `low`, `medium`, or `high`.  

---

## 2. Assumptions & Trade-Offs

- **No Sensor Data**: Speed and distance are judged by visual cues like wheel motion and relative frame timing.  
- **Hidden Road Markings**: Using the signpost as a proxy may introduce minor timing inaccuracies.  
- **1-Second Pause**: Chosen to distinguish true stops from brief slowdowns; can be refined later.  
- **Mixed Signals**: At intersections with both stop signs and traffic lights, we record both to help the model understand the trigger for stopping.  
- **Intersection Dynamics**: Traffic flow at crossroads differs from standalone stop signs, so we label these separately.  

---

## 3. Why This Helps the Model

- **Clear Labels** (complete vs. rolling vs. no stop) give precise targets for classification.  
- **Frame-Level Timing** focuses the model on the moments just before and after the stop event.  
- **Context Flags** (pedestrians, adjacent traffic, signal color) enrich the dataset, teaching the model to handle varied real-world scenarios.  
- **Dual Review & Confidence Scores** reduce labeling errors and allow us to filter out low-confidence examples, improving overall data quality.  
