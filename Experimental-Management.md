# Input
FSAnalyzer uses FSA files to extract peak profiles. These profiles subsequently can be used to extract information for phylogenetics or population genetics.
# Settings
FSAnalyzer uses settings that are derived from the structure of the FSA file (i.e. each file contains data from a specific sample; there is one channel with information from the size standard and there are 4 other channels with data for "FAM", "VIC", "NED" and "PET") and settings that are specific to the analysis only.
## FSA Settings
1. Sample definition
    1. Unique ID
    1. Filename.fsa
    1. Date and Time DEFAULT: FSA injection time (?)
    1. Name (e.g. taxon) DEFAULT: Filename(.fsa)
    1. Population (for SSR) DEFAULT: dPop
    1. Region (for SSR) DEFAULT: dReg
    1. Dye channels 
        1. LIZ channel: always active
        1. Other channels: DEFAULT: all active
    1. Notes (e.g. PCR product wasn't purified)
1. Channel definition
    1. Size standard dye
        1. Unique ID [sD0, sD1, ...]
        1. Name (e.g. LIZ-500, LIZ-1200)
        1. Sizes of the standard fragments DEFAULT: LIZ-500 fragments
        1. note: user chooses size standard in dropdown menu, not by selecting a configuration file. At program start, the configuration folder is checked for size standard definitions. They are loaded and can be selected. If none are available user may choose a file. Definition file: "Name: fragSize1, fragSize2, ..."
    1. Fluorescent dye(s) 
        1. Unique ID [fD0, fD1, ...]
        1. Dye name DEFAULT [FAM, VIC, NED, PET] (alternatives YAKYE, ATTO550, ATTO565, etc.)
        1. Locus / Marker name DEFAULT = Dye name

## Analysis Settings
1. FSA Data file(s) [linked to sample by unique ID]
    1. Include in analysis: BOOLEAN
1. Peak Detection settings
    1. Threshold
1. Peak Data files(s) [linked to sample by unique ID]
    1. Dye: Unique ID
1. Analysis type (i.e. TBP or SSR)
    1. TBP settings
    1. SSR settings