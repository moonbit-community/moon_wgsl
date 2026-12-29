# moon_wgsl developer tools

This workspace-only module contains command line tools used by repository
checks. It is not part of the public package split and is not published by the
multi-module release script.

Repository checks run on MoonBit-owned implementations and fixtures. The tools
module does not build or invoke an external implementation oracle.

`check_release_archives.mbtx` packages every publishable module, verifies the WGSL
and WESL zip files, then tests those two archives together in a fresh workspace.
This catches dependency-version and build-script assumptions hidden by the
repository's source workspace.
