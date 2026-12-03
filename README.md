# dusk-down-simulation
An simplistic simulation of 1,000,000 Satellite in a Dawn-Dusk orbit. Built with an AI agent (GPT-6.1 Terra)

https://pierre-muth.github.io/dusk-down-simulation/

Assuming the satellites goal is computing and always solar panels always face the sun.

Each point represents a 10 × 10 m Sun-facing panel. Its front reflects 10% diffusely and 5% in an energy-normalized glint lobe with a 1° half-width at half maximum; its back is dark. A flat mirror's glint points back toward the Sun, so it peaks when the observer is in that direction from the satellite.

Brightness includes projected area, inverse-square distance and Earth eclipse. The atmosphere is an approximate clear-sky model: blue daylight, sunward twilight colours, a space-view limb, and simplified ground-view extinction and sky contrast. It omits clouds, weather and detailed scattering; pixel exposure is not calibrated, so visible dots do not imply naked-eye visibility. Red eclipse markers are diagnostic, not reflected light.

The clock starts at the device's current UTC time; the year is kept internally for leap years but not displayed. Station time is local mean solar time (UTC plus longitude divided by 15° per hour), not civil time: time zones, daylight saving and the equation of time are not included. Earth rotates once per mean solar day relative to the Sun. Solar declination uses an approximate annual formula for the simulated UTC date and updates at UTC midnight; the date control changes that date while preserving the time of day. Warp is linear between −1× and 1× and logarithmic beyond.

One million satellites are distributed as evenly as possible among the selected shells. Base altitude is the inner perigee; spacing is between shell perigees. At nonzero eccentricity altitude and speed vary along each orbit: a satellite is fastest at perigee and slowest at apogee. Periods shown are the two-body Keplerian values.

Elliptical paths use Kepler's equation, with first-order secular J2 corrections to mean anomaly and perigee rotation. Inclinations use the first-order J2 Sun-synchronous node rate; the node is held fixed relative to a mean Sun. Eccentricity does not prevent Sun synchronism, but perigee rotates and a dawn–dusk plane can still enter eclipse, especially as season changes. This simplified model omits short-period perturbations, drag, other gravity terms and real Sun right-ascension variation; it is not operational orbit prediction. Changing orbit settings redefines the orbits at the simulation's start epoch. For tracking real satellites from TLE or OMM data, a dedicated SGP4 library such as satellite.js is more appropriate.

Node spread is angular, not hours of local time. Earth and its shadow are spherical/cylindrical; penumbra, the Sun's finite disc, real panel optical properties, spacecraft attitude and mutual occultations are omitted. The shadow status is a conservative perigee-based check, not an eclipse count.
