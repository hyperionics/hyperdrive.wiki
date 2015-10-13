## Actual tasks
- [x] Proof the orbits (kinda done)
- [x] Learn about and implement flattening effects
- [x] Get the rotational dynamics of the system down (past MPhys reports will help)
- [x] Develop speedier method for calculation of orbit properties
- [ ] Try analysing a "decoupled" hyperion rotation phase space (Poinsects of many different anomalies)
- [ ] Singular Value Decomposition
    - [ ] See if we can do it with data-mining libraries.
- [ ] Stay frosty

## Would be nice
- [x] Try to make results array structured. 
    - [x] Actual column headings much better than having to guess at indices again 
    - [now have dictionary of views of results array, #ad67604]
- [ ] Use astropy for coordinates/elements stuff, maybe
    - [ ] See if using SkyCoord would slow things down
- [x] Clean up plot
    - [x] Should probably label our axes
    - [x] see if we can get things on the same figure
    - [x] include readouts of key numbers rather than just printing them
- [ ] Report that weird Fortran bug
- [ ] Use Amazon's computing resources to run our code
- [ ] See how applying for Polaris time works
- [ ] Split the program up so we don't have to run the whole thing every time
- [ ] Try to dataframe the shit up so we don't have to rely on a great big CSV and we can maybe implement out-of-core processing.