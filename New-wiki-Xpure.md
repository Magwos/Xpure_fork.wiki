# Introduction

Xpure is a library performing spin masks, coupling matrix, pseudo-spectra and purified pseudo-spectra computations. It can perform those computations separately on different bins, as described in [Grain et al (2009)](https://arxiv.org/abs/0903.2350). It is also able to apodize maps.

In order to compute spin masks, two approach can be used with Xpure :
* mask apodization: apodize a binary mask with a given radius + compute 1st and 2nd derivative of apodized mask
* Optimized: mask spins optimization within ell binning (which can be later used to compute coupling matrix and pseudo-spectra within those same ell binning, from

Then:
* construct Mll matrices for all spins masks
* spectra estimation : computes spectra from data maps given in argument
* spectra simulation : generate simulations if cl model given in argument

Xpure also takes a 'mode' argument :
* 0 : standard pCl (Xpol)
* 1 : Pure speudo (pure E and pure B)
* 2  : hybride (standard E, pure B)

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

    nside = healpix resolution
    lmax = maximum multipole (should not exceed 2*Nside)
    maskBinary =   same input.fits as for 'myapodizemask' 
    window_spin0 = output.fits of 'myapodizemask'
    inverseNoise = inverse noise weighting
    output_spin0 = path/to/mask_spin0
    output_spin1 = path/to/mask_spin1 
    output_spin2 = path/to/mask_spin2
 
call ex : 
    scalar2spin param_spin.par


## Optimization
The binary `optimalmasks_PCG` takes in arguments:

    iteration_max = ${ITERATION_MAX}
    accuracy = PCG accuracy (in 1.e-10 units)
    lmax = max ell
    nbin = number of apodized masks
    BinFile = binfile.txt (! format .txt !! )
    nside = resolution
    fwhm = float : Beamwidth in arcminute
    maskBinary = $mask.fits
    cell = cell.fits , input fiducial spectra : vector of length 2lmax+2, with lmax+1 for EE spectrum and lmax+1 for BB spectrum
    noise = noisemap.fits : a .fits file of resolution nside, with each pixel noise value {$ \sigma_p^2 = (\sigma_n /60/180)^2 $} for a noise level of {$ \sigma_n [\mu K.arcmin] $}. Does not depend on nside !
    output_spin0 = path/to/mask_spin0
    output_spin1 = path/to/mask_spin1
    output_spin2 = path/to/mask_spin2

call

    optimalmasks_PCG pcg_param.par


## Compute mode-coupling matrix : 

The binary `xpure_create_mll` takes in argument a parameter file that contains :

    nside = healpix resolution
    lmax = maximum multipole (should not exceed 2*Nside) %color=red% it is very likely that too low lmax can cause spectrum bias due to bad mll construction when using x2pure routine with optimized spins masks. 
    nmask =  number of apodized masks used to build the Mll
    maskfile${i}_T  = ${output_spin0_I1}_bin${i}.fits
    maskfile${i}_E_spin0 = ${output_spin0_P1}_bin${i}.fits
    maskfile${i}_E_spin1 = ${output_spin1_P1}_bin${i}.fits
    maskfile${i}_E_spin2 = ${output_spin2_P1}_bin${i}.fits 
    maskfile${i}_B_spin0 = ${output_spin0_P1}_bin${i}.fits
    maskfile${i}_B_spin1 = ${output_spin1_P1}_bin${i}.fits
    maskfile${i}_B_spin2 = ${output_spin2_P1}_bin${i}.fits
    mllfile_TT_TT_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_TT_TT_BinMask${i}.fits
    mllfile_EE_EE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEE_EE_pcg${i}.fits
    mllfile_EE_BB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEE_BB_pcg${i}.fits
    mllfile_EE_EB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEE_EB_pcg${i}.fits
    mllfile_BB_BB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinBB_BB_pcg${i}.fits
    mllfile_BB_EE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinBB_EE_pcg${i}.fits
    mllfile_BB_EB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinBB_EB_pcg${i}.fits
    mllfile_TE_TE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTE_TE_pcg${i}.fits
    mllfile_TE_TB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTE_TB_pcg${i}.fits
    mllfile_TB_TE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTB_TE_pcg${i}.fits
    mllfile_TB_TB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTB_TB_pcg${i}.fits
    mllfile_EB_EB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEB_EB_pcg${i}.fits
    mllfile_EB_EE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEB_EE_pcg${i}.fits
    mllfile_EB_BB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEB_BB_pcg${i}.fits

*Note : each mask/mll are labeled with a number 'i' corresponding to the apodizaed mask number used.*

call

    xpure_create_mll createMll.par


## Spectra estimation

The binary `xpure` takes in argument a parameter file that contains :

    nside = healpix resolution
    nmaps = number of maps (if cross-correlation). %color=red% Not tested yet
    nmask =  number of apodized masks used to build the Mll
    inpCellfile = input spectra for simulation (not needed if data maps provided)
    inpBellfile = spectra beam.fits
    bellfile${j} = spectra beam.fits of map j
    mapfile${j} = map j.fits
    lmax = lmax binning ? %color=red% it is very likely that too low lmax can cause spectrum bias due to bad mll construction when using x2pure routine with optimized spins masks. 
    lmaxSim = %color=blue% lmax used in simulation ?  %color=red% it is very likely that too low lmax can cause spectrum bias due to bad mll construction when using x2pure routine with optimized spins masks. 
    maskfile${i}_T  = ${output_spin0_I1}_bin${i}.fits
    maskfile${i}_E_spin0 = ${output_spin0_P1}_bin${i}.fits
    maskfile${i}_E_spin1 = ${output_spin1_P1}_bin${i}.fits
    maskfile${i}_E_spin2 = ${output_spin2_P1}_bin${i}.fits 
    maskfile${i}_B_spin0 = ${output_spin0_P1}_bin${i}.fits
    maskfile${i}_B_spin1 = ${output_spin1_P1}_bin${i}.fits
    maskfile${i}_B_spin2 = ${output_spin2_P1}_bin${i}.fits
    mllfile_TT_TT_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_TT_TT_BinMask${i}.fits
    mllfile_EE_EE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEE_EE_pcg${i}.fits
    mllfile_EE_BB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEE_BB_pcg${i}.fits
    mllfile_EE_EB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEE_EB_pcg${i}.fits
    mllfile_BB_BB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinBB_BB_pcg${i}.fits
    mllfile_BB_EE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinBB_EE_pcg${i}.fits
    mllfile_BB_EB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinBB_EB_pcg${i}.fits
    mllfile_TE_TE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTE_TE_pcg${i}.fits
    mllfile_TE_TB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTE_TB_pcg${i}.fits
    mllfile_TB_TE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTB_TE_pcg${i}.fits
    mllfile_TB_TB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinTB_TB_pcg${i}.fits
    mllfile_EB_EB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEB_EB_pcg${i}.fits
    mllfile_EB_EE_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEB_EE_pcg${i}.fits
    mllfile_EB_BB_${i} = ${OUTPUTMLL}/mll_ns${NSIDE_USER}_spinEB_BB_pcg${i}.fits
    noise_biasT_1 = noise bias temperatur = pixel temperature noise {$ \sigma_t $} = sigmaT1
    noise_biasT_2_2 = noise bias cross ? %color=red% Not tested yet
    noise_biasT_1_2 =  %color=red% Not tested yet
    noise_biasP_1 =  noise bias polar = pixel polar noise {$ \sigma_p = \sigma_t * \sqrt 2$} = sigmaP1
    noise_biasP_2_2 =  noise bias cross ? %color=red% Not tested yet
    noise_biasP_1_2 =  %color=red% Not tested yet
    sigmaT1 = pixel temperature noise {$ \sigma_t $}
    sigmaP1 = pixel polar noise {$ \sigma_p = \sigma_t * \sqrt 2$}
    bintab = binning.fits (ex: [2,10,50, 100] will compute spectra between 2 and 10, then between 10 and 50, and 50 to 100, then 100 to lmax.
    mask_list = masklist.fits , array that maps which spectra bin must be computed with which apodized mask. Ex : [1,1,2,3] will use the first apodized mask for the two first bin, then the second mask for the third bin, and finally the third mask for the last bin. 

call

    xpure xpure.par

* notes :
**Too much jobs nodes can bias the reconstructed spectra !**