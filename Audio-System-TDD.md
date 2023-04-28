### Audio Manager - Created by Oscar Wilkinson

The audio manager was created to have only one instance of a class present in order for audio to be passed into the audio engine supplied within Scarle. It generates an audio engine when initialised and passes the reference of it whenever a sound is generated within the class. A sound can be started anywhere within the code by using the event system and calling the filename of the required WAV file (WAV files are the only sound files that Scarle can handle with).

Once any sound was finished playing it would remove the sound instance from the list of current sounds. If the sound that finished was associated with music, then it would instead go to the next music in the queue. However, if it reaches the end of the queue it would instead shuffle the music queue to a random order as shown below.
    
    void AudioManager::ShuffleMusic()
    {
        int temp_index = music_index_array[6];
        do {
            unsigned seed = std::chrono::system_clock::now().time_since_epoch().count();
            shuffle(music_index_array.begin(), music_index_array.end(), std::default_random_engine(seed));
        } while (music_index_array[0] == temp_index);
    }

It would shuffle the music array, and would make sure it would not replay the same song at the beginning.

### Sound Class - Created by Sebastien LLewellyn
The reason the sound class was created is for the game to be able to play the sounds/music from the sounds folder. The function will check the name of the sound file and check if it is a WAV as this is the only file type that scarle can use for audio. Finally, the sound will then use the audio engine that scarle provides to play the sound with the set volume, pitch and pan. These parameter's can be changed by altering the variables. This section will then link to the created audio manager that will handle how the sounds/music are played.

    Sound::Sound(AudioEngine* _audEngine, std::string _filename)
    {
	    std::wstring_convert<std::codecvt_utf8<wchar_t>> converter;
	    std::string fullpath = "../Sounds/" + _filename + ".wav";
	    std::wstring wFilename = converter.from_bytes(fullpath.c_str());

	    m_sfx = std::make_unique<SoundEffect>(_audEngine, wFilename.c_str());
	    if (m_sfx)
	    {
		m_sfx->Play(m_volume, m_pitch, m_pan);
	    }
    }

It will then play the sound from the file and depending on different set variables, it would either repeat the sound/music or play it once.

Sound docs FROM SEB

[<== Back to Wiki Home](https://github.com/jHompsUWE/Afterlife-Architects-v2/wiki)
***
Worked on by Oscar Wilkinson and Sebastien LLewellyn.