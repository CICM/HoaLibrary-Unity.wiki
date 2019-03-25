# Installation

The HoaLibrary plugin for Unity is available for Mac and Windows and supports **Unity 2017.1** or newer.

In order to make the *HoaLibrary* plugin to work in Unity, follow the informations below:

## Download

- Download and install Unity [here](https://unity3d.com/get-unity/download)

- Download the latest **HoaLibrary.unitypackage** from the [releases page](https://github.com/CICM/HoaLibrary-Unity/releases) of this repository.

## Install

- Open an existing project or create a new one.

- Import the **HoaLibrary.unitypackage** you just downloaded by using the **Assets** > **Import Package** > **Custom Package** menu.

## Configure your project to use the HoaLibrary plugin.

Go to **Edit** > **Project Settings** > **Audio** and select `HoaLibrary Spatializer` as the Spatializer Plugin :

<img width="541" alt="HoaLibrary Unity - Project Settings" src="https://user-images.githubusercontent.com/1750257/54838928-0b684b80-4cca-11e9-9b80-f897c1f8fe90.png">

## AudioSource configuration

The AudioSource output must be routed to an Audio Mixer that has the `HoaLibrary Renderer` spatializer plugin on it. You will find a default one in the **Assets** > **HoaLibrary** > **Resources** folder called `HoaLibraryAudioMixer`.

You will also need to check the **Spatialize** option and set the **Spatial Blend** parameter to 1.

## Components

You can, optionally, attach the **HoaLibraryAudioSource** script (found in **Assets** > **HoaLibrary** > **Resources**) to the object that owns the AudioSource to control some additional spatializer parameters.

<img width="439" alt="HoaLibrary Unity - AudioSource component" src="https://user-images.githubusercontent.com/1750257/54839756-d3fa9e80-4ccb-11e9-9497-0abce2b045d9.png">

This component has just two parameters : 
- The **Gain** can be used to add more gain to this source.
- The **optim** parameter sets the ambisonic optimisation to use for this source.
  - *Basic* means no optim
  - *MaxRe* correspond to the energy vector optimization.
  - *inPhase* correspond to the energy and velocity vector optimization

## Demos

You will find two demos in the HoaLibrary package.
Navigate through **Assets** > **HoaLibrary** > **Demos** to explore them.

<img width="1552" alt="HoaLibrary for Unity package" src="https://user-images.githubusercontent.com/1750257/54919682-bd3d8d00-4f01-11e9-8ef6-f94215f0245f.png">