# Mid Presentation

## Introduction

- Problem
    - Remembering the place and time of the travel (dates) are hard, and making a travel log is hard.
    - Have to find hard to see others full travel log.
- Lack of Competitive Landscape
    - Date Pop: Only curated travel routes available (for sale).
    - Instagram: Social networking service. It is only meant to share your story, so user has to write one by one by user’s hand.
- Solution of our service, `Footprinter`
    - Focus on recording where you went, and also make it easy to record by our automated sorting system using photo’s metadata.
    - Save and share by `trace`, the `footprint` of your travel of that day, so users can share their memory of travel as a whole.
    - Filter by tags (place, time, …) to get useful information, help your future travel scheduling.
- Customer
    - Who wants to save there record of the trip.
    - Who wants to search other’s travel log, or search for useful information in other’s travel.
    

# Design (1m)

- Terminology
    
    Footprint: Recording a particular place with a photograph
    
    Trace: List of footprints on specific date.
    

- Introduce key feature of our software.
    1. Extract metadata of photo file.
    2. Predict the spot where the picture is taken → By category, sorted by distance.
    3. Helping people record their memories in a particular place.

# Demo (4m)

- Home
    - Calendar
    - Show different footprints on change of selected dates
- Upload Photos
    - Demonstrate that you can upload multiple photos
    - Click Start Analysis Button
- Edit Footprints
    - Edit Footprints analyzed by the server
    - Demonstrate our place recommendation with multiple photos
- Footprint Detail
    - Show details of footprint with using Map API
- Explore Others’ Traces
    - List other’s traces
