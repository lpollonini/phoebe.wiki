PHOEBE requires pre-loading some information about the optical probe to monitor the quality of the incoming fNIRS data. Unlike previous versions of PHOEBE, this information consists only of the 3D location of all optodes (sources, detectors) and fiducial points, and it can be provided in different ways:

* loading a TXT file containing all 3D locations formatted according to [Homer/AtlasViewer](http://homer-fnirs.org/faq/#digptstxt) (i.e., the typical ***digpts.txt***) 

* loading a TXT file containing all 3D locations created with the user-friendly point-and-click tool [NIRSite](https://support.nirx.de/software) by NIRx (login required to download).

* creating a new layout by using the point-and-click placement tool available in the menu Probe->Create.