# Synthetic Aperture Radar

Synthetic Aperture Radar (SAR) is a powerful technique used in the field remote sensing to gather information about a surface or object from a distance. 

## What is Remote Sensing

*Drawn from https://earthdata.nasa.gov/learn/backgrounders/remote-sensing*

"Remote sensing" is just acquiring information from a distance - often from aircraft and satellites. The altitude these sensors operate in has important implications on the kind of data they collect, as well. For instance, satellites operate in several types of orbits around the Earth, grouped into three broad classes:

| Name | Altitude |
| ---- | -------- |
| Low  | 160-2000km |
| Medium | 2000-35500km |
| High | 35500+ |

At 35786km, orbital speed will match rotational speed, and the satellite is at *geosynchronous orbit* (GSO). If it is above the equator, it is more precisely in *geostationary orbit*, which enables a satellite to stay above the same position on the Earth's surface with minimal work exerted.

Low-earth orbits allow satellites to be in multiple orbital tracks, allowing it to gather data from across the globe relatively quickly. Medium-orbits take ~12 hours to complete an orbit, and these orbits are consistent and highly predictable. Accordingly, these are useful for telecommunications and GPS satellites. Higher orbits (e.g., GSO's) capture nearly identical views of Earth with each observation, and provide almost continuous coverage of one area.

### Observing with Electromagnetic Spectrum

Different wavelengths of light/waves are absorbed or reflected by atmospheric elements like clouds or CO2, while some pass through the atmosphere unimpeded - for instance, microwaves pass through clouds, whereas visible light does not. Every substance on Earth reflects, absorbs, or transmits energy, and the amount of varies with the wavelength of light used for sensing.

### Sensors

There are two broad types of sensors:

| Type | Source of Energy | 
| ---- | ---------------- |
| Passive | The Sun |
| Active  | Self-Provided |

Passive Sensors detect light which is emitted from sources other than the sensor itself, which in the majority of cases will be the Sun. Due to the reliance on the Sun's light, these sensors operate in the visible, infrared, thermal infrared, and microwave portions of the electromagnetic spectrum (EMS), all of which are not suited for penetrating cloud cover.

Active sensors operate (usually) in the microwave band and can penetrate the atmosphere and cloud coverage. SAR is a kind of active sensor.

### Resolution

The resolution of a sensor can be measured in four distinct ways:
- Radiometric
- Spatial
- Spectral
- Temporal

*Radiometric resolution* is the amount of information per pixel, or the sensitivity of the sensor. 8-bit resolution, for instance, indicates there are $2^8 = 256$ potential values per pixel. Higher radiometric resolution allows for finer discrimination between differences in energy reflectance and is necessary to distinguish subtle differences in an image.

*Spatial resolution* is the spatial area represented by each pixel in the image. Lower numbers (e.g., thirty meters vs 1km) correspond to finer spatial resolution. 

*Spectral resolution* is the ability to discern finer wavelengths (i.e., to have more and narrower bands). A sensor is *multispectral* if it has 3-10 bands. *Hyperspectral* sensors have hundreds or thousands.

*Temporal resolution* is the time between observations of the same area, and depends on the orbit, sensor characteristics, and "swath width". GSO's allow much finer temporal resolution. 

High Spatial, Spectral, and Temporal resolution are hard to achieve simultaneously. High spatial resolution might mean a narrower swath, thus decreasing temporal resolution, and so on for other pairings. 

## On Synthetic Aperture Radar Specifically

*Drawn from https://earthdata.nasa.gov/learn/backgrounders/what-is-sar*

SAR is an active data collection means where the signal is responsive to surface characteristics of structure and moisture. 

The *synthetic* part of SAR refers to the *synthetic aperture* on the sensor, where a sequence of acquisitions from a short antenna are combined to simulate a much larger antenna, providing higher spatial resolution data.

SAR uses a variety of wavelengths/frequencies grouped into different bands, each of which is more suited for different purposes:
| Band | Frequency | Wavelength | Application |
| ---- | --------- | ---------- | ----------- |
| X | 8-12 GHz | 3.8-2.4cm | High res. SAR |
| C | 4-8 GHz | 7.5-3.8cm | SAR Workhorse; ocean navigation |
| S | 2-4 GHz | 15-7.5cm | SAR-based Earth observation |
| L | 1-2 GHz | 30-15cm | Medium res. SAR; high-penetration |

Wavelength has important implications for how the signal interacts with the surface. For example, X-band (wavelength of about 3cm) can't penetrate forest coverage very well, but L band (wavelength of ~23cm) performs much better in this regard. Of course, wavelength doesn't just impact penetration into forests, but also into land coverage like soil and ice.

### Polarization

*Polarization* is the orientation of the plane in which transmitted waves oscillate. Horizontal (H) and vertical (V) polarizations are typical. Signals can be emitted and received in either polarization, allowing, for instance, for VH signals (emitted in vertical, received in horizontal). The signal strengths in different polarizations allows for inference into the structure of the imaged surface based on scattering from rough surfaces, volume, and double bouncing.
- Rough surface scattering is sensitive to VV
- Volume scattering (caused by leaves and branches, for instance) is sensitive to VH or HV
- Double bounce is sensitive to HH

![Demonstration of different types of scattering](https://github.com/charlesjhill/senior-design/blob/main/Imagery/f1cb43e531d241458e90fe8c0bcc9af9.png)

The wavelength and penetration depth of a signal also impacts which types of scattering are going to be more prevalent as well. Low penetration is more exposed to rough surface scattering, whereas penetrating signals get more volume and double-bounce scattering (if you are imaging a forest, for instance)

![Demonstration of wavelength on scattering](https://github.com/charlesjhill/senior-design/blob/main/Imagery/dc75e65b9f944e70af220b14dcbe89e4.png)

### Data Format

*from https://elib.dlr.de/82313/1/SAR-Tutorial-March-2013.pdf*

The received signal forms a two-dimensional data matrix of complex type, where the real/imaginary parts are amplitude and phase values, respectively. The first dimension corresponds to the range direction (perpendicular the flight path), and the second dimension is associated with the the azimuth.

### Speckle

*From https://en.wikipedia.org/wiki/Speckle_(interference)#Signal_processing_methods*

*Speckle* is an effect observed in SAR images caused by the presence of many elemental scatterers with a random distribution inside a resolution cell. It appears in areas with distributed scatterers where the radar wavelength is comparable to surface roughness. It is commonly referred to as "noise", but the effect is not reduced by increasing transmission signal power (unlike other kinds of noise). Mitigating speckle is accomplished via different *multi-look* techniques. This is a kind of averaging across the multiple "looks" at the target achieved in a single radar sweep which decreases image resolution but improves their interpretability. 

A second method involves adaptive and non-adaptive filters on the signal processing. Non-adaptive filters might be based on mean and median within a given rectangular area of pixels, where median filters tend to be better at preserving edges and eliminating spikes than mean.

Speckle is also weaker in very high-resolution systems, since the number of elemental scatterers per resolution cell decreases. 
