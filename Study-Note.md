Welcome to the ijkplayer wiki!

Study Note:
static OSStatus MyAURenderCallback (
              void                        *inRefCon,
              AudioUnitRenderActionFlags  *ioActionFlags,
     const AudioTimeStamp
    UInt32
    UInt32
    AudioBufferList
) { /* callback body */ }
*inTimeStamp,
inBusNumber,
inNumberFrames,
*ioData
The ioActionFlags parameter lets a callback provide a hint to the audio unit that there is no audio to process. Do this, for example, if your app is a synthetic guitar and the user is not currently playing a note. During a callback invocation for which you want to output silence, use a statement like the following in the body of the callback:
*ioActionFlags |= kAudioUnitRenderAction_OutputIsSilence;

