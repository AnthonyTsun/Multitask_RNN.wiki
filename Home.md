Welcome to the Multitask RNN!

Recent works, EEG signals are represented by one unique frequency and then fed into the subsequent learning model. Neglecting different frequencies of EEG signals can be detrimental to activity recognition because a particular frequency of EEG signals is more helpful to recognize some activities. Inspired by this idea, we propose to extract EEG signals with different frequencies and introduce a novel Multi-task deep learning model to learn the human intentions.

This repository is the open Python code and EEG data:

"Sample.mat" contains 29738 rows, with per row is one EEG sample has 193 elements. The first 62 elements (1:64) are the alpha rhythm, second 64 elements (65:128) are beta rhythm, the third 64 elements (129:192) are raw eeg record, and the last element (193) is the label data of the sample in this raw. Data collected by BCI2000 system, sample from an open database eegmmidb, see the details here:http://www.physionet.org/pn4/eegmmidb/.

eeg_multitask_rnn.py is a multitask RNN model using tensoflow, some basic comments of the code is contained in the code. Download and try it for your own data.

This is a little simple and more comments in the code will be added later.