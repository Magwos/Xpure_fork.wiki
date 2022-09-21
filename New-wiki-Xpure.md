# Introduction

Xpure is a library performing spin masks, coupling matrix, pseudo-spectra and purified pseudo-spectra computations. It can perform those computations separately on different bins, as described in [Grain et al (2009)](https://arxiv.org/abs/0903.2350). It is also able to apodize maps.

In order to compute pseudo-spectra, the following procedure can be applied :
* mask apodization: apodize a binary mask with a given radius + compute 1st and 2nd derivative of apodized mask, using the routine `apodizemask`
* spin masks : mask spins optimization within ell binning (which can be later used to compute coupling matrix and pseudo-spectra within those same ell binning), using `scalar2spin` or `optimalmasks_PCG`
* coupling matrices : construct Mll matrices for all spins masks, using `xpure_create_mll`
* spectra estimation : computes spectra from cl model or data maps (depending of what is given in argument) using the `xpure` routine




Xpure also takes a 'mode' argument (for `xpure_create_mll` and `xpure`) :
* 0 : standard pCl (Xpol)
* 1 : Pure speudo (pure E and pure B)
* 2  : hybrid (standard E, pure B)

# Note for utilisation 

Except if specified otherwise, Xpure works with fits files associated with certain conventions :
* Matrices are recorded and used in one dimension, using C-like order, with the column axis index changing fastest than the line axis index
* If not specified, maps will be assumed to be in ring ordering (and not nested ordering)
* All fits files are assumed to be in the following order : header as the first element of the file, then data as the second element of the file. This is automatically done for the maps by healpy with the `write_map` function (in Python)
* Some fits file given as parameters won't be verified by Xpure, in particular on their sizes, which can lead to some unexpected results, so please verify the size of each data file corresponds to what Xpure is expecting




# Compilation

The compilation of Xpure can be done by renaming one of the `makefile_*` file (with * being possibly "cori", "edison", "hopper", "magique3" or "ulysses" depending on the machine used) into `makefile`, then using the command `make` in the directory containing the `makefile` and the `*.c* and `*.h` files.

It can also be done by running the waf file of the directory, following the installation procedures of the `README.md` file.

If one is willing to build or update a makefile, the library [s2hat](https://apc.u-paris.fr/APC_CS/Recherche/Adamis/MIDAS09/software/s2hat/s2hat/docs/S2HATdocs.html) (and [pures 2hat](https://apc.u-paris.fr/APC_CS/Recherche/Adamis/MIDAS09/software/pures2hat/pureS2HAT.html) which is installed with the latter) is needed, in addition to Healpix, CFITSIO (not supported by NERSC anymore), FFTW and SPRNG.

Binary files will then be created in a newly created directory `build`, within the Xpure main directory.


# Routines details

## Apodization
The binary `apodizemask` takes in argument 

    binary mask path, 
    the output path of the apodized mask, 
    the radius of apodization. 
    minpix (unkown parameter)
    inside (unkown parameter)

call 

    apodizemask ${BINARY_MASK} ${APODIZED_MASK} -minpix 1 -inside 1 -radius ${radius}


## Spins Masks
The binary `scalar2spin` takes in argument a parameter file that contains :

    nside = healpix resolution, expected as int and power of 2
    lmax = maximum multipole, epxected as int
    maskBinary = same input.fits as for 'myapodizemask' (or binary mask in fits file of size 12*nside^2)
    window_spin0 = output.fits of 'myapodizemask' (or apodized mask in fits file, of size 12*nside^2)
    inverseNoise = inverse noise weighting for each pixel of the map, fits file with data of size 12*nside^2
    output_spin0 = path/to/mask_spin0
    output_spin1 = path/to/mask_spin1 
    output_spin2 = path/to/mask_spin2

All 3 outputs will be returned as fits files containing data from spin masks 0, 1 and 2


An example call of the routine could be, if the parameters described above are in a file named `param_spin.par` : 
    scalar2spin param_spin.par


## Optimization
The binary `optimalmasks_PCG` takes in arguments:

    nside = healpix resolution, expected as int and power of 2
    lmax = maximum multipole, expected as int
    nbin = number of bins in which computations will be done, which also corresponds to the number of apodized masks returned for each spin
    fwhm = float beamwidth in arcminute
    iteration_max = maximum number of iterations for PCG, expected as int
    accuracy = PCG accuracy (in 1.e-10 units)
    BinFile = file containing the edges of the binning, with the last element in the file forming a bin with lmax, expected as a .txt file (! format .txt !! )
    maskBinary = same input.fits as for 'myapodizemask' (or binary mask in fits file of size 12*nside^2)
    cell = fits file, input fiducial spectra : vector of length 2lmax+2, with lmax+1 for EE spectrum and lmax+1 for BB spectrum
    noise = .fits file of resolution nside, with each pixel noise value {$ \sigma_p^2 = (\sigma_n /60/180)^2 $} for a noise level of {$ \sigma_n [\mu K.arcmin] $}. Does not depend on nside !
    output_spin0 = path/to/mask_spin0 without the .fits ending for the file
    output_spin1 = path/to/mask_spin1 without the .fits ending for the file 
    output_spin2 = path/to/mask_spin2 without the .fits ending for the file 

The routine will complete the path of the output files with "_bin1.fits" for the first bin, then "_bin2.fits" for the second, etc. All of those files must then be reused in the following routines.

Note that either the `accuracy` or the `iteration_max` will be the main constraint for the PCG to stop, and it may stop before converging if `iteration_max` is too low.

In order to run this routine, one may call :

    optimalmasks_PCG pcg_param.par


## Compute mode-coupling matrix : 

The binary `xpure_create_mll` takes in argument a parameter file that contains :

    nside = healpix resolution, expected as int and power of 2
    lmax = maximum multipole, expected as an int, %color=red% it is very likely that too low lmax can cause spectrum bias due to bad mll construction when using x2pure routine with optimized spins masks. 
    nmasks =  expected as an int, number of apodized masks used to build the Mll (either 1 if `scalar2spin` was used, or corresponding to the `nbin` parameter if `optimalmasks_PCG` was used)
    mode = expected as an int, either 0, 1 or 2 corresponding respectively to the Standard, Pure or Hybrid mode (as described in Introduction)

In addition to those parameters, the parameter file must also contains the path for spin masks and the output mixing matrices. If only one bin is considered (for instance if `scalar2spin` was called, or `optimalmasks_PCG` with `nbin=1`), then the `${i}` in the definition of the parameters must only be replaced with `1`. If `optimalmasks_PCG` with `nbin` superior to 1, then the following parameters must be repeated in the the parameters file for each bin, replacing `${i}` by 1 to `nbin`.

    maskfile${i}_T  = spin 0 mask fits file in the form of ${output_spin0_I1}_bin${i}.fits, of resolution nside
    maskfile${i}_E_spin0 = spin 0 mask fits file in the form of ${output_spin0_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_E_spin1 = spin 1 mask fits file in the form of ${output_spin1_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_E_spin2 = spin 2 mask fits file in the form of ${output_spin2_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_B_spin0 = spin 0 mask fits file in the form of ${output_spin0_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_B_spin1 = spin 1 mask fits file in the form of ${output_spin1_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_B_spin2 = spin 2 mask fits file in the form of ${output_spin2_P1}_bin${i}.fits, of resolution nside
    mllfile_TT_TT_${i} = path/to/Mll_TT_TT_pcg${i}.fits
    mllfile_EE_EE_${i} = path/to/Mll_EE_EE_pcg${i}.fits
    mllfile_EE_BB_${i} = path/to/Mll_EE_BB_pcg${i}.fits
    mllfile_EE_EB_${i} = path/to/Mll_EE_EB_pcg${i}.fits
    mllfile_BB_BB_${i} = path/to/Mll_BB_BB_pcg${i}.fits
    mllfile_BB_EE_${i} = path/to/Mll_BB_EE_pcg${i}.fits
    mllfile_BB_EB_${i} = path/to/Mll_BB_EB_pcg${i}.fits
    mllfile_TE_TE_${i} = path/to/Mll_TE_TE_pcg${i}.fits
    mllfile_TE_TB_${i} = path/to/Mll_TE_TB_pcg${i}.fits
    mllfile_TB_TE_${i} = path/to/Mll_TB_TE_pcg${i}.fits
    mllfile_TB_TB_${i} = path/to/Mll_TB_TB_pcg${i}.fits
    mllfile_EB_EB_${i} = path/to/Mll_EB_EB_pcg${i}.fits
    mllfile_EB_EE_${i} = path/to/Mll_EB_EE_pcg${i}.fits
    mllfile_EB_BB_${i} = path/to/Mll_EB_BB_pcg${i}.fits

*Note : each mask/mll are labeled with a number 'i' corresponding to the apodized mask number used.*

One should also note that not all mixing matrices correlations will be computed.

In order to run this routine, one shoudl call

    xpure_create_mll createMll.par


## Spectra estimation

The binary `xpure` takes in argument a parameter file that contains :

    nside = healpix resolution, expected as int and power of 2
    lmax = maximum multipole, expected as int %color=red% it is very likely that too low lmax can cause spectrum bias due to bad mll construction when using x2pure routine with optimized spins masks.
    nmaps = number of maps (if cross-correlation), expected as an int %color=red% Not tested yet
    nmasks =  number of bins in which computations will be done, which also corresponds to the number of apodized masks returned for each spin and the number of apodized masks used to build the Mll
    mode = expected as an int, either 0, 1 or 2 corresponding respectively to the Standard, Pure or Hybrid mode (as described in Introduction)
    


One must also provide the paths for the spin masks and mixing matrices for each bin `${i}`, from `1` to `nbin` (or simply with `${i}`equal to 1 if there is only 1 bin) :

    maskfile${i}_T  = spin 0 mask fits file in the form of ${output_spin0_I1}_bin${i}.fits, of resolution nside
    maskfile${i}_E_spin0 = spin 0 mask fits file in the form of ${output_spin0_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_E_spin1 = spin 1 mask fits file in the form of ${output_spin1_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_E_spin2 = spin 2 mask fits file in the form of ${output_spin2_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_B_spin0 = spin 0 mask fits file in the form of ${output_spin0_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_B_spin1 = spin 1 mask fits file in the form of ${output_spin1_P1}_bin${i}.fits, of resolution nside
    maskfile${i}_B_spin2 = spin 2 mask fits file in the form of ${output_spin2_P1}_bin${i}.fits, of resolution nside
    mllfile_TT_TT_${i} = path/to/Mll_TT_TT_pcg${i}.fits
    mllfile_EE_EE_${i} = path/to/Mll_EE_EE_pcg${i}.fits
    mllfile_EE_BB_${i} = path/to/Mll_EE_BB_pcg${i}.fits
    mllfile_EE_EB_${i} = path/to/Mll_EE_EB_pcg${i}.fits
    mllfile_BB_BB_${i} = path/to/Mll_BB_BB_pcg${i}.fits
    mllfile_BB_EE_${i} = path/to/Mll_BB_EE_pcg${i}.fits
    mllfile_BB_EB_${i} = path/to/Mll_BB_EB_pcg${i}.fits
    mllfile_TE_TE_${i} = path/to/Mll_TE_TE_pcg${i}.fits
    mllfile_TE_TB_${i} = path/to/Mll_TE_TB_pcg${i}.fits
    mllfile_TB_TE_${i} = path/to/Mll_TB_TE_pcg${i}.fits
    mllfile_TB_TB_${i} = path/to/Mll_TB_TB_pcg${i}.fits
    mllfile_EB_EB_${i} = path/to/Mll_EB_EB_pcg${i}.fits
    mllfile_EB_EE_${i} = path/to/Mll_EB_EE_pcg${i}.fits
    mllfile_EB_BB_${i} = path/to/Mll_EB_BB_pcg${i}.fits

It is possible (although not compulsory) to provide different masks for each bin with the following parameter, to be added to the parameters file :
 
    mask_list = masklist.fits , array that maps which spectra bin must be computed with which apodized mask. Ex : [1,1,2,3] will use the first apodized mask for the two first bin, then the second mask for the third bin, and finally the third mask for the last bin. 



For each map, one must add to the parameter file the beaming of each map, replacing `${j}` by 1 to `nmaps`. If only one map was provided, then `${j}` must be replaced with `1`
    bellfile${j} = spectra beam.fits of map j, with size lmax+1


One can also provide a specific binning scheme for the final pseudo-spectra output, otherwise no binning will be performed :
    bintab = binning.fits (ex: [2,10,50, 100] will compute spectra between 2 and 10, then between 10 and 50, and 50 to 100, then 100 to lmax


Xpure allows for two possibilities for the map over which the final pseudo-spectra will be derived. Either the map is provided in the form of :

    mapfile${j} = map j.fits

With `${j}` being replaced by 1 to `nmaps` for each map provided.

The second possibility is to provide the initial C_\ell with some other parameters regarding the computation of the map :

    inpCellfile = input spectra for simulation (not needed if data maps provided), fits file expected with data of size lmaxSim+1
    inpBellfile = spectra beam.fits expected with data of size lmaxSim+1
    lmaxSim = %color=blue% lmax used in simulation ? excpected as an int,  %color=red% it is very likely that too low lmax can cause spectrum bias due to bad mll construction when using x2pure routine with optimized spins masks. 

Note that either one or the other possibility is sufficient, it is not necessary to indicate both the parameters if you already provide a  map and for the computation of a map.
In the latest tests however, it seems Xpure had some problems generating the map.

If one wants to add some white noise to the map, the following parameters can be added to the parameter file for each map `${j}` :

    sigmaT${j} = pixel temperature noise {$ \sigma_t $}, expected as a float for each map
    sigmaP${j} = pixel polar noise {$ \sigma_p = \sigma_t * \sqrt 2$}, expected as a float for each map

For each map as well, a noise bias can be optionally added to the parameter file in order to remove some noise to the pseudo-spectra :

    noise_biasT_${j} = noise bias temperature = pixel temperature noise {$ \sigma_t $} = sigmaT1, expected as a float for each map
    noise_biasP_${j} = noise bias polar = pixel polar noise {$ \sigma_p = \sigma_t * \sqrt 2$} = sigmaP1, expected as a float for each map

Finally, the output must be given by :
    pseudofile = path/to/pseudofile without the .fits ending for the file 
    cellfile = path/to/cellfile without the .fits ending for the file 

The `pseudofile` spectra correspond to spectra obtained before decoupling (before the inversion of the mixing matrix), while the `cellfile` spectra correspond to spectra after decoupling.

** The returned spectra will have the following ending added :** `_mask${i}_${j}_${k}.fits`
The `${i}` corresponds to the number of bin as before, except for the file `_mask0_` which contain the resulting spectra combining all bins, while `${j}` and `${k}` both correspond to the number of the map among the ones provided (which will be `0` for both if only one map is provided).

The routine `xpure` will indeed create new coupling matrix, with each column corresponding to the differents bins considered, and combine as well the spectra such that the part of the raw spectra corresponds to each bins 

To run this routine, one may call :

    xpure xpure.par

Note that if lmax is not provided, it will be automatically put to `3*nside-1`

* notes :
**Too much jobs nodes can bias the reconstructed spectra !**