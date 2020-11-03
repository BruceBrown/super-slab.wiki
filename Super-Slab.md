# super-slab

The crate super-slab is built on top of slab. I wrote it as part of d3 testing and performance improvements. One of the many things I ran into was having newly created objects force the slab to reallocate. In a perfect world, you'd know what capacity you need and just reserve that amount. While that may work well for many applications, it doesn't work as well for a server. Instead, I wanted to pick a large enough initial capacity and then add capacity in chunks as needed, which is what super-slab does. It then hides all of that and exposes an API that wraps Slab's API. For most cases, it should be a drop-in replacement. It literally took me 5 minutes to replace the Slab usage in d3 with SuperSlab.

I decided to package and make super-slab available as a means of contributing back to the community. Enjoy.
