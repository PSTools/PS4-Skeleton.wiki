# PS4 Saving game data

## Storing save data
Unity provides access to save data storage via the [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) class.

## PlayerPrefs
To use the [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) class on PS4, you need to enable [PlayerPrefs](https://docs.unity3d.com/ScriptReference/PlayerPrefs.html) support in the PS4 Player Settings. To do this, go to Edit > Project Settings > Player Settings, and select the PS4 tab in the Inspector window. Navigate to Other Settings and check the PlayerPrefs support checkbox.

You can configure the save file used by PlayerPrefs to set the user and file descriptions as displayed in the PS4 system settings. Use the PS4PlayerPrefs class to do this. To set the icon used for the save file in the PS4 system settings, go to Player Settings > Save Data Image, which is available when PlayerPrefs support is enabled. The save file created is 10MiB. 2MiB is reserved by PS4 Save Data memory, and a total of 8MiB is available for all PlayerPref values.

Application.Quit() does not trigger an automatic save of PlayerPrefs on PS4. This is because applications cannot be directly terminated on PS4. Call PlayerPrefs.Save directly to save changes to PlayerPrefs.

## DLC saved to download storage
You can host your own DLC and then you can download it to download storage via the [WWW](https://docs.unity3d.com/ScriptReference/WWW.html) class.

### WWW class on PS4
WWW.LoadFromCacheOrDownload is not implemented on PS4, so you cannot use it to store WWW downloads.
Instead, save downloaded files using the System.IO.File class.

```csharp
string filePath = Application.persistentDataPath + "/myAssetBundle";
// Download if file doesn't exist
if (!System.IO.File.Exists(filePath))
{
    var wwwDownload = new WWW("myfancyhost/ps4dlc");
    yield return wwwDownload;
    System.IO.File.WriteAllBytes(fullPath, wwwDownload.bytes);
}
// Load using WWW to access Asset Bundle
var wwwFileload = new WWW("file://" + filePath);
yield return wwwFileload;
AssetBundle bundle = wwwFileload.assetBundle;
Object obj = bundle.LoadAsset("myAsset");

//You can also use this method to download files and store it inside the 
// /data/ folder of the ps4 however you wont be able to use them as assets then
```