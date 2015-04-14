# Tutorial Sample Data

## Organelle

The sample was run on two different instruments and preprocessed using different preprocessing methods

Sample Name | Instrument | Processing
----------- | ---------- | ----------
`OrganelleOrbiBPIFilter` | Orbitrap Elite | Peaks less than 5% of the base peak intensity were removed
`OrganelleOrbiMS2Denoise` | Orbitrap Elite | Most intense peaks within a moving window were kept
`OrganelleQTOF` | microTOF-Q | Bruker proprietary preprocessing


## TDP43

The sample was run on the `microTOF-Q` and consists of a relatively pure sample of a single protein.

Sample Name | Instrument | Processing
----------- | ---------- | ----------
`TDP43.mgf` | microTOF-Q | Processed with Bruker Data analysis
