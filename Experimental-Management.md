# Input
FSAnalyzer uses FSA files to extract peak profiles. These profiles subsequently can be used to extract information for phylogenetics or population genetics.
# Settings
FSAnalyzer uses settings that are derived from the structure of the FSA file (i.e. each file contains data from a specific sample; there is one channel with information from the size standard and there are 4 other channels with data for "FAM", "VIC", "NED" and "PET") and settings that are specific to the analysis only.
## FSA Settings
1. Sample (data acquisition)
    1. Unique id
    1. Date and Time DEFAULT: FSA injection time (?)
    1. Name (e.g. taxon) DEFAULT: filename(.fsa)
    1. Population (for SSR) DEFAULT: dPop
    1. Region (for SSR) DEFAULT: dReg
    1. Notes (e.g. PCR product wasn't purified)
1. Channel and name of the size standard (e.g. LIZ-500, LIZ-1200)
    1. Sizes of the standard fragments DEFAULT: LIZ-500
    1. note: user chooses size standard in dropdown menu, not by selecting a configuration file
1. Channel and name of the fluorescent dye (e.g. FAM, VIC or YAKYE, NED or ATTO550, PET or ATTO565, etc.)
    1. Name of the locus / marker

## Analysis Settings
1. FSA Data file(s)
    1. do analysis (boolean)
1. Peak Data files(s)
    1. dye
1. Analysis type (i.e. TBP or SSR)
    1. TBP settings
    1. SSR settings