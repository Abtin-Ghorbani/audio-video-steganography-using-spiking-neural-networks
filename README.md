# Audio-Video Steganography Using Spiking Neural Networks

This project was developed as part of **COMP40731 – Artificial Cognitive Systems**.

The work explores two applications of Spiking Neural Networks (SNNs). The first part uses neural spike patterns to encode audio information and hide it inside video frames. The second part focuses on building and testing a multi-layer SNN, with experiments on neural activity, lateral inhibition and spike-based learning.

The project combines ideas from computational neuroscience, signal processing and image processing, with a focus on understanding how information can be represented, transferred and reconstructed through neural activity.

---

## 1. Audio-Video Steganography Using SNNs

### Project Idea

The aim of this part was to develop a system that could hide audio information inside a video and later recover it.

Instead of placing the original audio samples directly into the video, the system first converts audio values into patterns of neural spikes. These patterns are then represented by numerical IDs and embedded into selected pixel values across the video frames.

The reverse process is used to extract the hidden information, recover the audio values and reconstruct the video.

### Processing Pipeline

**1. Extracting Audio and Video Data**

The input video was processed to obtain 30 frames and its stereo audio data. The left and right audio channels were handled separately so that the stereo information could be reconstructed later.

**2. Converting Audio Values into Spike Patterns**

Audio samples were converted into numerical values and represented through neural spike activity.

A group of six neurons was used to represent each value:
- Five neurons represented the digits.
- One neuron represented the sign of the value.

This provided a way to express numerical audio information as a pattern of spikes rather than storing the original values directly.

**3. Creating and Storing Spike Pattern IDs**

The generated spike patterns were identified and stored. Each unique pattern was assigned an ID, allowing the encoded information to be represented using these identifiers.

This also avoided storing the same spike pattern repeatedly.

**4. Embedding Information into Video Frames**

Selected pixel values in the video frames were used to store the encoded information. The process distributed the hidden data across the 30 frames.

The original frame data was used as the carrier for the encoded audio information.

**5. Extracting the Hidden Information**

The extraction process reversed the embedding steps. The system read the selected pixel values, recovered the stored IDs and used the spike pattern mappings to retrieve the corresponding numerical values.

**6. Reconstructing Audio and Video**

The recovered values were converted back into audio samples. The left and right channels were reconstructed separately and saved as a WAV file.

Finally, the reconstructed audio was combined with the extracted video frames to produce an MP4 file.

### Main Outcome

This part brought together neural spike encoding, audio processing and video pixel manipulation in one complete encoding and reconstruction pipeline.

It provided practical experience in representing numerical information through spike patterns and using those representations to transfer data between different media formats.

---

## 2. Spiking Neural Network Design and Learning Experiments

### Project Idea

The second part focused on the behaviour of a multi-layer Spiking Neural Network.

The aim was to investigate how spike signals move through a network, how inhibitory connections affect neural activity and whether learning rules based on spike timing could help the network reproduce input patterns.

The experiments were carried out using the NEST Simulator.

### Network Architecture

The network was designed around several layers and supporting components:

- **Input Layer:** Receives the input spike patterns and provides the initial neural activity.
- **Hidden Layer:** Processes incoming spikes and passes activity through the network.
- **Output Layer:** Produces the resulting spike patterns, which can be compared with the input.
- **Noise Layer:** Uses Poisson generators to introduce additional spike activity and test the network under noisy conditions.
- **Lateral Inhibition:** Uses inhibitory connections to reduce unwanted activity and influence competition between neurons.
- **Teaching Layer:** Provides additional spike signals to support supervised learning experiments.

The network was built using different neuron and connection models available in NEST.

### Lateral Inhibition and Parameter Tuning

One of the main experiments investigated how inhibitory connections affected the output spike patterns.

Different inhibitory weights and connection delays were tested. The purpose was to find settings that reduced the difference between the input and output spike trains.

Among the tested configurations:
- An inhibitory delay of **12 ms** produced better results.
- An inhibitory weight of **-1080** gave the lowest combined error reported in the experiments.

These values were the best-performing settings within the configurations tested, rather than universal settings for SNNs.

### Spike-Based Learning with STDP

The project also explored learning through Spike-Timing-Dependent Plasticity (STDP).

STDP changes synaptic strength according to the timing relationship between spikes in connected neurons. The experiments included **Triplet STDP**, which considers more complex spike-timing relationships than basic pair-based STDP.

A teaching layer was also used to support supervised learning between network layers.

The main objective was to reduce the difference between the input and output spike patterns through changes in synaptic connections.

### Evaluating Spike Patterns

Two spike-train distance measures were used to compare network activity:

**Victor–Purpura Distance**

Measures the difference between two spike trains by considering the cost of operations such as adding, removing or shifting spikes in time. It provides a way to assess how different two patterns are.

**Van Rossum Distance**

Compares spike trains by filtering their spike activity over time and measuring the difference between the resulting signals.

Using both measures provided two ways to examine how closely the output activity matched the input.

### Experimental Findings and Limitations

The experiments showed that inhibitory parameters had a noticeable effect on the network's output. The tested delay and weight settings helped identify configurations with lower spike-distance errors.

The Triplet STDP experiments showed an initial improvement: the distance between input and output spike patterns decreased during the early stages of learning. However, the error increased again during later training steps.

This suggested that the learning process was not stable throughout the experiment. Further work would be needed to control synaptic weight changes and improve the consistency of learning.

Rather than treating this as a fully solved learning problem, the experiments helped identify both the potential and the limitations of the tested approach.

---

## 3. Technologies and Tools

| Area | Technologies and Methods |
|---|---|
| Programming | Python |
| Numerical Processing | NumPy |
| Neural Simulation | NEST Simulator |
| Neuron Models | Integrate-and-Fire Neurons, Spike Generators |
| Neural Learning | STDP, Triplet STDP |
| Spike Generation | Poisson Generators |
| Signal Processing | Stereo Audio Processing, Audio Reconstruction |
| Video and Image Processing | OpenCV, Frame Extraction, Pixel Manipulation |
| Audio and Video Output | WAV and MP4 Reconstruction |
| Data Storage | JSON, HDF5, NumPy Arrays |
| Visualisation | Matplotlib, Spike Raster Plots |
| Network Evaluation | Victor–Purpura Distance, Van Rossum Distance |

---

## 4. Skills Developed

Through this coursework, I gained practical experience in:

- Designing and simulating multi-layer Spiking Neural Networks.
- Representing numerical information through neural spike patterns.
- Working with spike generators, inhibitory connections and teaching signals.
- Exploring STDP-based learning and analysing changes in synaptic behaviour.
- Processing stereo audio and reconstructing audio signals.
- Extracting video frames and manipulating image pixel values.
- Building an encoding and extraction pipeline across audio and video data.
- Analysing neural activity using spike raster plots and spike-train distance measures.
- Investigating network behaviour through parameter tuning and controlled experiments.

---

## 5. Project Structure

The main implementation and experiments are provided in the Jupyter Notebook.

The notebook contains:
- Audio and video extraction and processing.
- Spike-based audio encoding and decoding.
- Embedding and recovering information from video frames.
- SNN architecture design and simulation.
- Lateral inhibition and parameter experiments.
- STDP and Triplet STDP learning experiments.
- Spike-train evaluation and visualisation.

---

## 6. Running the Notebook

The project was developed in a Jupyter Notebook environment.

To run the experiments, you will need:
- Python and Jupyter Notebook.
- NEST Simulator for the SNN experiments.
- The Python libraries used for audio, video and numerical processing.
- The original input video file required by the audio-video section.

Some file paths may need to be updated to match your local environment. The input video and generated output files are not included in this repository.

---

## 7. Conclusion

This coursework explored two different aspects of Spiking Neural Networks: using spike patterns to represent and hide audio information in video frames, and studying how a layered SNN responds to noise, inhibition and learning rules.

The audio-video section resulted in an encoding and reconstruction pipeline, while the network experiments provided a closer look at spike-based learning and the effect of inhibitory parameters.

One of the main lessons from the work was that designing an SNN involves more than choosing a learning rule. Network structure, spike timing, inhibition and synaptic parameters all influence its behaviour and the stability of learning.
