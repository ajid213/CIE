# Food Waste from Restaurants

## Kitchen Waste Tracker

```mermaid
flowchart TD
 A["Staff enter date, meal, dish, portions prepared and portions left unsold"] --> B{"Counts complete and valid?"}
 B -->|No| C["Ask staff to correct the entry"]
 C --> A
 B -->|Yes| D["Group records by dish and meal for the week"]
 D --> E["Calculate the percentage of prepared portions left unsold"]
 E --> F["Show dishes with repeated leftovers in a weekly report"]
 F --> G["Manager adjusts the next batch and compares later records"]
```
