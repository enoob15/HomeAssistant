# Home Assistant Configurations

This repository contains custom Home Assistant blueprints and configurations.

## Blueprints

### Time-Based Motion Activated Lights

A flexible blueprint for motion-activated lighting with different brightness levels based on time of day.

**Features:**
- Motion sensor triggered automation
- Configurable time periods (Early Morning, Daytime, Evening, Night)
- Custom brightness levels for each period
- Optional color temperature settings
- Adjustable delays and transitions
- Enable/disable individual time periods

**Installation:**
1. Copy the blueprint URL from GitHub
2. In Home Assistant, go to **Settings → Automations & Scenes → Blueprints**
3. Click **Import Blueprint** and paste the URL
4. Create automations from the blueprint for each room

**File:** `motion-activated-lights-blueprint.yaml`
