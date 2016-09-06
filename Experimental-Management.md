# Input
FSAnalyzer uses FSA files to extract peak profiles. These profiles subsequently can be used to extract information for phylogenetics or population genetics.
# Settings
FSAnalyzer uses settings that are derived from the structure of the FSA file (i.e. there is one channel with information from the size standard and there are 4 other channels with data for "FAM", "VIC", "NED" and "PET") and settings that are specific to the analysis.
## FSA Settings
1. Channel and name of the size standard (e.g. LIZ-500, LIZ-1200)
    1. Sizes of the standard fragments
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