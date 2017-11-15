# Welcome to the LOFAR-MSSS wiki

## Purpose
This page is intended to give structure to the scripts and files provided in the repository and explain how things are connected together to do the data reduction.

This is very much under development.

## Processing steps
The text below is largely copied from the early draft of the MSSS catalog paper. References to [Paper 1](http://adsabs.harvard.edu/abs/2015A%26A...582A.123H) point to the MSSS Verification Field (MVF) paper.

### Data preparation
* _Initial flagging, demixing and averaging_. As described in [Paper 1](http://adsabs.harvard.edu/abs/2015A%26A...582A.123H), flagging was performed on the raw Measurement Sets using the AOFlagger technique (Offringa reference), demixed (van der Tol reference) to remove the influence of Cas A and Cyg A, and averaged to a compressed resolution of 4 50-kHz channels per subband and 4 seconds. One aspect that can be improved here later is that the demixing step was poorly implemented at the time. This limits our ability to useful use data around the bright A-team sources and we will return to those areas for a revised catalog.
* _Primary flux calibration_. Calibration from reference source (note limitation and further discussion in \S\,\ref{section:fluxscale}). Following calibration, contiguous sets of 10 Measurement Sets were combined to form 8 bands spanning 120-160 MHz, each with 2 MHz bandwidth and containing 40 channels.
* _Phase calibration_. Each band was individually phase self-calibrated using a local sky model (LSM) that was developed from existing catalogs (NVSS, others, fill in detail). Typical phase solutions are illustrated in [Paper 1](http://adsabs.harvard.edu/abs/2015A%26A...582A.123H).
* _Additional flagging_. Quality control procedures that were implemented during the development of the
final imaging step indicated that some baselines were found to have discrepant
amplitudes, causing striping in the image plane. These baselines could not be
filtered on the basis of flagging with the AOFlagger strategy, because on
those baselines the amplitude was systematically high for the entirety of the
7-minute snapshot within a single 2 MHz band. Instead, we
identified baselines with abnormal statistics (as determined by considering
statistics of all baselines together for each snapshot/band combination) and
removed them with NDPPP. We were able to run this step in parallel as each 
measurement set (MS) file was treated separately.

Next, the data were imaged and deconvolved in an iterative process that was designed to optimise the survey metrics presented in \S\,\ref{section:characterisation}.

* _Shallow imaging and initial mask generation_. (Steps 2-3 in master list) Imaging MSSS data is performed with `wsclean`
(Offringa+ 2014) for fields at declinations dec <35 degr.  We
initially run imaging with a shallow deconvolution strategy (total
1000 CLEAN iterations)  for all fields using the maximum
baseline length 6 klambda (TO BE UPDATED) (giving a resolution <45") and
implementing a "robust" parameter of -0.7 (Briggs 1995).  Output
data products of shallow deconvolution include individual band images
and multi-frequency-synthesis (MFS) image. All images were corrected
for the differential LOFAR beam using the `wsclean` option `-use-differential-lofar-beam`.
The MFS image was then convolved to the
spatial resolution of 45 arcsec using `miriad` which was later
used in order to generate a mask with [`pybdsf`](http://www.astron.nl/citt/pybdsm/)
(Mohan+Rafferty 2015). At this stage we also carried out a couple of tests: (i) 
the image noise level per band image was checked whether it is higher than 1 Jy/beam; (ii) the beam size per band 
image was also checked whether it is smaller than 45 arcsec; (See section \ref{beam_issue}). 
If these conditions were not met then these fields were
not imaged deeper and were set apart to be investigated further. When the shallow-imaging
step was completed the visual inspection of individual band and MFS images of all
fields were carried out. This allowed us to ...
* _Intermediate imaging stage_. (Step 4) As mentioned
above, the MFS image with the spatial resolution of 45 arcsec,
produced as our initial imaging step, was used to produce a mask with
`PyBDSF`. The mask was used while CLEANing the image deeper
(total 100000 CLEAN iterations). Before this step we measured
the noise level of the initial images in order to eliminate MSSS
fields with high image noise (>1 Jy/beam).  These fields were
investigated further in order to understand the reason of the high
noise level. These were mainly fields with bright sources in the field
such as A-team sources (Cygnus A, Casseopeia A, Taurus A and Virgo A).
These fields were not processed further and excluded from the final mosaicing.
* _Bootstrapping_ (Step 5) Because of the wide field of view LOFAR flux density calibration does 
not provide correct flux densities of sources because the derived solutions 
transferred from the calibrator to the source are not valid, unless the source and the ...
* _Initial mosaicing_. Bootstrap (to be fully described and characterised in \S\,\ref{section:fluxscale}), astrometry, SWARP step (steps 5-7)
* _Final mask and imaging_. (Steps 8-9). [...] To be continued
