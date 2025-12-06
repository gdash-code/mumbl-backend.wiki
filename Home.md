Welcome to the mumbl-backend wiki!

Future steps for refining lyric generation.

Currently able to send audio file using insomnia api client.

**1. Integrating Hugging Face Models**
You can use a Large Language Model (LLM) from the [Hugging Face Hub](https://huggingface.co/models) to take the raw Whisper output and refine it into more poetic or contextually accurate lyrics.

**Approach**: Use the Whisper transcription as a prompt for a text generation model (like a fine-tuned GPT-2 or Llama derivative) to "polish" the lyrics.

**Example Prompt**: "Refine these raw song lyrics, maintaining the meaning but improving flow and rhyme: [Whisper Output]"

**Tooling**: Look for models tagged with Text Generation or specifically lyrics generation (like a [pop-lyrics-generator-v1](https://huggingface.co/mradermacher/pop-lyrics-generator-v1-GGUF)) on the Hugging Face platform.

**2. Utilizing the Phoneme Dictionary**
Integrating a phoneme dictionary (like the CMU Pronouncing Dictionary) is key for developing rhyme, meter, and rhythmic consistency in your lyric refinement algorithm.

**Purpose**: Phonemes allow you to compare the sound of words, which is essential for determining a true rhyme (not just a word that looks like it rhymes).

**Implementation**: In Python, you can use libraries like:

NLTK's CMU Pronouncing Dictionary (nltk.corpus.cmudict) to get the phonemes for a word.

The pronunciation-dictionary package for robust language-independent dictionary loading and selection of pronunciations.

**Refinement Algorithm Steps:**

Get the Whisper transcription.

Use the LLM to generate candidate replacement words or phrases.

For rhyme and rhythm checks, get the phoneme representation of the word from the CMU dictionary.

Create a scoring function that prioritizes generated lyrics that match the stress patterns or rhyme patterns of the original line or previous lines. This can significantly improve the "singability" and poetic quality of the output.
