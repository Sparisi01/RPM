# RPM

Sample code for the RPM implementation use in the article "Efficient Physics Informed Inverse Heat Conduction Model for Temperature Sensing of Inaccessible Surfaces"

#### Authors 

Parisi Simone, Licciardi Alessadnro, Pizzi Marco, Rondoni Lamberto

#### Abstract 

Accurate temperature measurements are essential in many industrial processes, yet the surface of interest often cannot host a sensor. The temperature must then be inferred from a measurement taken behind a layer of solid material, which amounts to reversing heat diffusion, an ill-posed problem in which noise is amplified. This work presents a physics informed model for temperature reconstruction with a sensor in which the sensitive element sits behind an electrically insulating layer, designed for embedded hardware and small training sets. The specific sensor used for data collection is composed by multiple alumina layers and thermocouples, as explained in detail in the dedicated section. We propose the Regularization-Phase Model (RPM), which keeps the closed form of Tikhonov regularization in Fourier space and learns two real quantities per frequency, a regularization that may be negative and a phase. The regularization accounts for noise and for errors in the amplitude of the forward model, while the phase accounts for delays and for noise correlated with the signal. For the reconstruction error over the full record, the optimal parameters are shown to be unique and available in closed form, and the resulting operator coincides with the linear minimum mean square error estimator. In the experiments the parameters are learned numerically on the interior of the time domain, where the closed form guides the training. Experiments on synthetic data and a proof-of-concept experiment on a single measured profile show that RPM outperforms the considered Tikhonov regularization implementation when the forward model is inexact or the noise is correlated, at the cost of a Fast Fourier Transform, and that sensor delays can be read from the learned phase. Our study shows how physics can prescribe the structure of a learned model, leading to frugal and interpretable algorithms for smart temperature sensing.

#### Keywords

Inverse Heat Conduction; Tikhonov Regularization; Physics-Informed Machine 24
Learning; Ill-posed Inverse Problems; LMMSE; Soft Sensing