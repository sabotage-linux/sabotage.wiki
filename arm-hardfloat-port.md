https://wiki.debian.org/ArmHardFloatPort/VfpComparison

"The combination of -mfpu=vfp and -mfloat-abi=hard is not available in FSF GCC 4.4, but the CodeSourcery 2009q1 compiler (and later, current release is 2010q1) supports it as does FSF GCC 4.5."

that means in order to bootstrap sabotage, stage0 has to build gcc >= 4.5 with all its dependencies