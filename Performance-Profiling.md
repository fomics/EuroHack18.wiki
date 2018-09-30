A crucial component of the EuroHack is knowing which components to port to GPUs.  Profiling the code (already on CPUs) will give a good indicator.  Alistair Hart generously has provided some guidelines for profiling:

[Getting Ready for EuroHack](https://github.com/fomics/EuroHack15/blob/master/doc/getting_ready_to_EuroHack_Alistair.pdf)

Mandes Schoenherr of Cray has written an overview of profiling tools on an XC40 (albeit the installation at HLRS -- should be updated for CSCS)

[Cray Performance Analysis Toolkits](https://wickie.hlrs.de/platforms/index.php/CRAY_XC40_Tools#Perftools_:_Performance_Analysis_Tool_Kit)

**Profiling OpenACC programs** There are a number of ways to get simple profiling and debugging information, often only by turning on environment variables.  Alistair and Mandes have put together a quick overview of these simple techniques for both Cray and PGI.

[Getting Feedback at EuroHack](https://github.com/fomics/EuroHack16/blob/master/doc/getting_feedback_atEuroHack.pdf)

There are more complicated tools to profile OpenACC programs, which give you a nicer presentation of information.
As with all technology,  _the devil is in the details_.   Jean-Guillaume Piccinali and Ben Cumming put together the following profiling example for various programming paradigms, including OpenACC:

[OpenACC profiling examples for CSCS/USI Summer School](https://bitbucket.org/jgphpc/pug/issue/36/summer-school-openacc-cce-perftools)

[Cray CCE -h profile_generate](https://bitbucket.org/jgphpc/pug/issue/44/loop-work-estimates-cce-compiler-only)

[Cray Perftools API](https://bitbucket.org/jgphpc/pug/issues/45/perftools-api)

[Cray CRAY_ACC_DEBUG API](https://bitbucket.org/jgphpc/pug/issues/46/cray_acc_debug-api)

[Nvidia nvprof](https://bitbucket.org/jgphpc/pug/issues/39/summer-school-openacc-cce-nvvp-nvprof)