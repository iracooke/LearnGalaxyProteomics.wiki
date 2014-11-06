# Tutorial Sample Data

## Organelle

A purified organelle from Mouse cell lines was prepared as follows;

-- Piere To Describe

The sample was run on two different instruments and preprocessed using different preprocessing methods

Sample Name | Instrument | Processing
----------- | ---------- | ----------
`OrganelleOrbiBPIFilter` | Orbitrap Elite | Peaks less than 5% of the base peak intensity were removed
`OrganelleOrbiMS2Denoise` | Orbitrap Elite | Most intense peaks within a moving window were kept
`OrganelleQTOF` | microTOF-Q | Bruker proprietary preprocessing
