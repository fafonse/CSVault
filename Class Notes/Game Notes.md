## Skimobile design

The skiimobile will be simulated physically as a tricycle with rear-wheel drive. The front wheels have no power except steering and suspension. The back track will be simulated with either two small wheels, or a larger 1 wheel depending on handling performance.

The actual skimobile model will skin on top of the physical model, with the skii's themselves being animated with raycasts instead of physical suspension. 

For steering, it will be able to handle both analogue + keyboard controls. The steering will center itself when given no input, and will ease in/out when used digitally. Steering radius and speed will be configurable per skimobile.

The handlebars will also be tied to the steering angle, allowing for visual feedback and the option to add IK hand animations in the future.

Each part will also have it's own configurations open. The engine configurations will be relatively simple, but the front skis will have more options to allow for a "broken" skimobile handling.

Front skis (individually):
- Friction
- Suspension details

Configurations:
- Steering speed
- Steering range
- Suspension stiffness
- Suspension rebound
- Top speed
- Torque
- Braking force
- Weight