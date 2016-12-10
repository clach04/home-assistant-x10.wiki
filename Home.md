Eventually want to make a PR for https://home-assistant.io/components/light.x10/ to make Heyu dependency optional, adding Firecracker and Mochad support.

Steps:

1. cleanup readme with recent experience, add CM19 to known working devices (same for https://github.com/clach04/x10_any) - TODO
2. try using as a (custom component) light (rename to avoid conflict with light.x10). e.g. rename to hax10 tested and works - https://github.com/clach04/home-assistant-x10/tree/light_support in progress `x10_tng` - DONE
3. clean up required for #2 - cleanup config but do not implement validation changes with voluptuous (we'll get that for free from upstream), add dimmer support - DONE
4. test for a bit - IN PROGRESS
5. review light.x10 and add a new config option for driver/device type; `heyu` (default if not set), `cm17a` (maybe rename to `firecracker`, and `mochad`. Feedback from https://community.home-assistant.io/t/dimming-control-over-x10-lights-lamps/7507 ?
6. then hack in code from #2/#3 into official HA x10 component
