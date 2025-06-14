This needs the llama.cpp version of gguf-py to work at the moment, not the pip one as that one does not have the python quantization code yet.

You can extract the patch again with `git diff src\llama.cpp > lcpp.patch` if you wish to change something