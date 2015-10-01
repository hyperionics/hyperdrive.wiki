**_29/09/15_**
First meeting with Richard. He's great. Gave us papers by prev. students and starting point for Saturn system. Told us to get orbits of S, T, H going and measure variation in separation.

**_30/09/15_**
Not a great start. First tried using np.integrate.ode to do the numinting, since it would let us use Runge-Kutta-Dormand-Prince, but got a weird-ass Fortran error. Switched to np.integrate.odeint, which at least gave us numbers. Everything a bit suspicious, though. Velocities look highly anomalous. Will plot tomorrow to get a better idea.

**_01/10/15_**
Got a plot set up, velocities definitely very anomalous. Turned out we had gravity in the wrong direction. Then turned out we thought LN2 was F=m^2*a, so with that fixed had actual orbits. Calculations for eccentricities and period set up. Indices fixed so we're plotting the right vectors. ***Meeting with Richard:*** Next task is to add in rotational factors and J2, J4.