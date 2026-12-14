# Brain artery mesh teaser

This preview contains the first 100 synthetic brain artery mesh cases, from `case_000000` through `case_000099`.

## Files

- `metadata.csv` contains one row per case with the case ID, aneurysm count, source phantom name, and branch diameters in millimeters. Each branch has its own column.
- `mesh_files/` contains a VTK mesh and a JSON metadata file for each case. Both filenames match the `case_id` in the CSV.
- Each JSON records vessel segment radii in millimeters, aneurysm parameters, and the model transformation.

Branch diameters in the CSV are twice the recorded vessel radii. When radii vary across line cells within a branch, the CSV reports the arithmetic mean diameter and the JSON preserves the individual radii. 

## Methodology

Each mesh starts from the arterial geometry of either an XCAT phantom [1] or the MIDA head and neck model [2]. We extract the arterial centerlines and retain the existing segment labels for XCAT. We label the MIDA centerlines using the same anatomical segments and naming scheme. We then assign segment diameters for mesh generation using the minimum and maximum diameters reported for the corresponding arteries in the literature. For an application, see Thompson et al. [3], and a technical note is also under way.

## Limitations

- The vessel centerlines inherit their curvature and branch junction locations from the source phantom. The overall model transformation can change the position, orientation, and scale of the vessel tree.
- Segment-specific diameter variations are limited to vessels in and around the circle of Willis. The preview therefore samples a limited range of vascular anatomy.

## References

1. Segars WP, Sturgeon G, Mendonca S, Grimes J, Tsui BMW. 4D XCAT phantom for multimodality imaging research. *Medical Physics*. 2010;37(9):4902–4915. [doi:10.1118/1.3480985](https://doi.org/10.1118/1.3480985)
2. Iacono MI, Neufeld E, Akinnagbe E, et al. MIDA: A multimodal imaging-based detailed anatomical model of the human head and neck. *PLOS ONE*. 2015;10(4):e0124126. [doi:10.1371/journal.pone.0124126](https://doi.org/10.1371/journal.pone.0124126)
3. Thomson E et al., TESTA. Under review

## Disclaimer

The contents of this presentation represent the views of the author(s) and do not necessarily represent the views or policies of the U.S. Food and Drug Administration (FDA), the Department of Health and Human Services (HHS), or the U.S. Government.

The mention of commercial products, their sources, or their use in connection with material reported herein is not to be construed as either an actual or implied endorsement of such products by the Department of Health and Human Services. This is a contribution of the U.S. Food and Drug Administration and is not subject to copyright.

## Full release

The full dataset, including the corresponding simulated CT angiography (CTA) scans, is planned for release in January 2027.
