I used Gemini web app to create me a 3D visualization program on How electric field lines originate and terminate depending on the charge. 
Model- Gemini Neon (High) 
I used only few sentences to explain. 

Prompt-
I want you to create a program that can explain this concept visually in brief details, using proper Mathematical and Physics foundations.
Line of electric force are drawn in such a way that the tangent to a line of force gives the direction of the resultant Electric Field there. This way Electric field lines are represented originating from a positive charge, and terminating into a negative charge.
This definition is easy to understand, but difficult to visualize. Use proper structure to explain this in 3D space.

Response from Gemini-
I will now create an interactive 3D Electrodynamics visualization lab designed to make the definition and geometry of electric field lines intuitive in three-dimensional space. The application will walk step-by-step from isotropic radial fields and flux density to the core vector-superposition tangent rule—allowing you to orbit freely in 3D, glide a test charge along any curved field line, and see how the resultant electric field vector remains strictly tangent to the curve at every point.

-That file-

I have built the interactive 3D Electric Field Lines & Tangent Visualizer (electric_field_3d.html). Here is a quick summary of what it includes:
​4 Structured Learning Modules: Progresses from Origin, Termination & 3D Flux Density (comparing equal-area Gaussian patches at r_1 and 2r_1 to visualize the 1/r^2 inverse-square law) to the Core Tangent & Vector Superposition Rule, 3D Multi-Charge Topologies (Dipole, Like Charges, Unequal +2q/-q, and a non-planar 3D Quadrupole), and a full 3D Sandbox Lab.
​Exact 3D Tangent & Superposition Proof: Uses 4th-order Runge-Kutta (RK4) integration of \frac{d\vec{r}}{ds} = \frac{\vec{E}}{\vert{}\vec{E}\vert{}} and glides a test charge P along any 3D field line. At P, individual Coulomb vectors \vec{E}_1, \vec{E}_2 and their dashed 3D parallelogram visibly sum to the gold resultant vector \vec{E}_{\text{net}}, locked tangent to the curve (\hat{T}\cdot\hat{E} = 1.0000) alongside live SI telemetry.
​2D Textbook Slice vs. Full 3D Space: Switch instantaneously between a flat XY slice and full 3D rotational space, and toggle flowing directional pulses (+ \to -), a 3D vector field lattice, and orthogonal equipotential slices (\vec{E} = -\nabla V).
​Let me know if you would like to add a dynamic test-particle trajectory simulator (to contrast a particle's actual inertial path against curved field lines) or additional continuous charge distributions like a charged ring or parallel plates!