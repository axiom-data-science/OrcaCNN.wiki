This page is the location for the reporting related to the 2019 GSoC project titled [OrcaCNN: Detecting and Classifying Killer Whales from Acoustic Data](https://github.com/ESIPFed/gsoc/issues/17)

Student: [Abhishek Singh](https://github.com/ZER-0-NE); Mentor: [Jesse Lopez](https://github.com/yosoyjay); ESIP POC: [Annie Bryant Burgess](https://github.com/abburgess)

### Community Bonding Period (May 6th - May 27th):

Activity:

* Established a communication protocol with [Jesse](https://github.com/yosoyjay)
* Being very active since the beginning of the project, I have a fair idea of the requirements and the vision of the project. I've communicated the same to [Jesse](https://github.com/yosoyjay).
* We've decided to keep a consistent code style throughout and to use CoLab for pre-processing and further training.
* To keep complexity at a minimum and to aid in further template matching process, we decided to pre-process audio files into images as of now.
* With the help of the [pre-processing steps mentioned and coded out](https://github.com/ZER-0-NE/OrcaCNN-Demo), we will be proceeding the same way.
* Once we get the [data](https://github.com/axiom-data-science/OrcaCNN/issues/7) within a few days, I will be [standardizing and visualizing the samples](https://github.com/axiom-data-science/OrcaCNN/issues/8)

Next Week's Agenda:

* [Standardize and Visualize](https://github.com/axiom-data-science/OrcaCNN/issues/8)

### May 28 - June 10:

Activity:

* Currently, the data is being uploaded into Google Cloud from the drives Jesse received from Dan.
* For starters, a pre-processing script has been [written with details on the PR](https://github.com/axiom-data-science/OrcaCNN/pull/9) and some changes were made to fit into standards ([#10](https://github.com/axiom-data-science/OrcaCNN/pull/10), [#11](https://github.com/axiom-data-science/OrcaCNN/pull/11)).
* We are looking to label the incoming data in cloud and to load them efficiently into colab, where further development of the model would take place.
* The data has been uploaded around June 2nd.
* As discussed with Jesse, a script ([#12](https://github.com/axiom-data-science/OrcaCNN/pull/12)) was developed which divides the samples into fixed-size chunks and compute their spectrogram while maintaining the directory structure.
* I'll be starting the labeling work for now and we are expecting Dan to fill us on the actual categorization of data on 12th June when he'll be back from the field work.

### June 10 - June 17:

Activity:

* The Pre-Processing script was complete with this [pull](https://github.com/axiom-data-science/OrcaCNN/pull/15) and can be seen [here](https://github.com/axiom-data-science/OrcaCNN/tree/master/PreProcessing). The Readme has also been updated for new users to catch up on the work.
* I'm looking for ways to optimize the [Colab notebook](https://github.com/axiom-data-science/OrcaCNN/pull/14) for saving of spectrogram images.
* Moving to the next stage, I've started the labelling work after checking in with Jesse. Currently, I'm downloading the images of both `1s` (which I'll be using) and `3s`(just in case `1s` doesn't work as expected) chunks which I'll be labelling for the detection and classification model.
* Dan still seems to be in the field and he is supposed to provide us the correct labelling for the classification of pods. There's still time, so we can wait for a few more days.

### June 18 - June 24:

Activity:

* For chunkSize of `1s`, there seem to be around `161k` samples for the 14 years of data Dan provided. I will be labelling them into positive and negative classes for the **detection model** hopefully by the end of this week.