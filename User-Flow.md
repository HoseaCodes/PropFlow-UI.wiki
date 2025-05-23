---

## **User Flow Diagram (Text-Based)**

```
[ Landing Page ]
     |
     v
[ Sign Up / Login ]
     |
     v
[ Onboarding Wizard ]
     ├── Step 1: Enter Property Details
     ├── Step 2: Define Host Goals (e.g., Maximize Profit, Improve Ratings)
     └── Step 3: Add Optional Guest Reviews (copy/paste or connect data)
     |
     v
[ Dashboard Home ]
     ├── See Weekly Report Summary
     ├── Occupancy % + Avg Rate Graph
     ├── Review Analysis Summary (GPT)
     └── Recommendations Panel
             ├── Dynamic Price Suggestion
             ├── Amenity Upgrade Tip
             └── Feedback Fix Action

     |
     v
[ Weekly Email Notification ]
     ├── Summary of occupancy + rates
     ├── GPT-generated guest feedback insights
     ├── “Read full report” → links to dashboard
     |
     v
[ User Actions ]
     ├── Adjust Airbnb listing (pricing, messaging, amenities)
     ├── Request a custom insight from AI Copilot (e.g., “What happened last March?”)
     ├── Export PDF (future)
     |
     v
[ Next Week’s Report is Generated Automatically ]
     ├── Loop continues via Node Cron
     └── Data feeds improve predictions over time
```

---

## **User Roles & Flow Segments**

### **For First-Time Users**

* **Objective**: Show value in <5 minutes.
* Flow: `Sign Up → Onboarding Wizard → First Report Preview → Email Follow-up`

### **For Returning Users**

* **Objective**: Make the report habitual + actionable.
* Flow: `Login → Dashboard → Weekly Report → Quick Wins → AI Copilot (advanced)`

---