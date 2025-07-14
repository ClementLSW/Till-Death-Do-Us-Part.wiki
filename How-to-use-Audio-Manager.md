# Audio Manager

## Audio Groups
Under the AudioManager, add AudioGroups to the respective sfx/dialogue/bgm fields. The **groupName** is the identifier of an sfx. An AudioGroup can contain 1 or more AudioClips.

For example, when the "Shoot" SFX has multiple variants, put them all under a single Audio Group and call the group something like "Shoot".

## Playing Audio
In the AudioManager there are the functions to play the sfx/dialogue/bgm as needed (string: group name required to lookup).

For SFX, use `PlaySFXOneShot(string sfxGroupName);`. The **groupName** parameter is what you set in part 1.

For Dialogue, use `PlayDialogue(string dialogueId);`. **dialogueId** here refers to the group name of the AudioGroup under the dialogue field.

For BGM, same as dialogue: `PlayBGM(string bgmGroupId);`.

### Best Practices
* SFX Audio Groups should have 1 or more Audio Clips
* BGM Audio Groups should have 1 or more Audio Clips
* Dialogue Audio Groups should have **ONLY** 1 Audio Clip

## Things to note
* System randomizes for SFX and BGM if available
* SFX will not be cut immediately, keep sfx clips short
* Dialogue will be interrupted once next dialogue is played
* BGM will be interrupted once next BGM is triggered

## Credits
@IcedKlementi