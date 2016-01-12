### Code Organization
Having tried to extend the SteelSeries I ended up creating a new library. The API is has changed.
I tried to make the library easier to change and/or extend.

There are five main packages

1 Core      -  This is the bulk of the library. 
               Model classes for each sub component of the dials.  
               Factory classes for each type of sub component. 

2 Displays   - main dials classes - similar to the SteelSeries
               These are where the dial or gauge is built, layer by layer.

3 Extension  - addons for glyphs

4 FX  - future

5 Swing   - The bulk of the demos.  
            The panel classes use the facade pattern. 
