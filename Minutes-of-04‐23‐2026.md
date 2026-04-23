Talked about compatibility and the proposed compatibility statement.

Jacob suggested that the compatibility be defined with respect to the documented behavior. Changes in undocumented areas aren't major releases, they can be fixed in patch release and then improve the documentation.

Should have a per-release compatibility table somewhere in the docs.

w.r.t. compatibility statement -- let's add a specific section about intentional incompatibilities.

Let's add an KNOWN-INCOMPATIBILITES.md file that's referenced from our documentation pages. It'll provide per-release details.

Need an issue for resp2 vs resp3. There is currently no testing w.r.t. this feature.

The build machinery is vulnerable to build vs deployment machine differences. We need to make sure that the bundle targets a specific instruction set variant. Need to open a bundle issue for this.



