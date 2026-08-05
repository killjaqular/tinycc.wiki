I had a conversation with the Idea Fairy and thought it would be interesting to improve TinyCC's portability by embedding its standard headers, runtime libraries, and object files directly into the `tcc` executable.

Rather than depending on files installed elsewhere on the host filesystem, `tcc` would treat these resources as an internal archive and extract or access them at compile time.

While the use cases for this feature are admittedly niche, they can be valuable. For example, if a user has permission to place the `tcc` executable in a directory but cannot install its accompanying headers or libraries into system locations, the compiler would remain fully functional because it carries its own toolchain resources with it.

Additional benefits include:

Simplified deployment as a single executable. Improved portability across systems with restricted filesystems. Easier distribution of a known-good toolchain without requiring installation. Better reproducibility by ensuring the compiler always uses the exact headers and runtime objects it was built with.

The embedded resources could be stored as a simple archive appended to the executable or placed in a dedicated linker section. At runtime, `tcc` would locate the archive relative to its own image instead of searching the host filesystem.