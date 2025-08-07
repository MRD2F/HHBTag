# HH-BTag

**HH-BTag** is a neural network-based jet identification algorithm designed for tagging jets originating from Higgs boson decays in the context of Higgs pair production (HH → bbττ) in proton-proton collisions at √s = 13 TeV.

## Overview

Jet identification is a fundamental component of the physics program at the LHC and plays a key role in analyses with jets in the final state. This repository contains the code and methodology behind the development of **HH-BTag**, a novel neural network (NN)-based tagger developed to identify jets from the decay channel H → bb̄ in the HH → bb̄τ⁺τ⁻ final state.

The study is based on Monte Carlo samples from Run II of proton-proton collisions at √s = 13 TeV and considers both resonant and non-resonant production modes of Higgs boson pairs.

## Highlights

- Implements a deep learning algorithm for b-jet identification from H → bb̄ decays.
- Improves performance over existing discriminators in both resonant and non-resonant Higgs pair production modes.
- Trained and validated using simulated datasets from the CMS detector at the LHC.
- Used in the CMS analysis for non-resonant HH → bb̄τ⁺τ⁻ production.

## Application

The **HH-BTag** model has been used to select the two b-jet candidates in the CMS search for non-resonant Higgs boson pair production, in final states with two bottom quarks and two tau leptons. The methodology and results are also documented in the associated thesis.

## Citation

If you use this work or code in your research, please cite the corresponding CMS analysis and/or thesis documentation.

