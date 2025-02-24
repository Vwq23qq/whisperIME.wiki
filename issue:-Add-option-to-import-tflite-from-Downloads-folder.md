It may tricky to add option to import tflite from Downloads folder. 
Workaround: Download models from here: https://huggingface.co/DocWolle/whisper_tflite_models/tree/main

use the small and base "transcribe-translate" models and whisper-tiny.en.tflite

Rename to: "whisper-base.tflite" "whisper-small.tflite" "whisper-tiny.en.tflite"

Open file manager and put files in Android/data/org.woheller69.whisper/files folder

If you have Android 14 you may need to create a shortcut to the built-in but stripped file manager com.android.documentsui which has no icon. Install and run Activity Manager from F-Droid. Search "documentsui" and create a shortcut for "FilesActivity". With this file manager you will have write access. (Or use Marc Files from Google Play which does the same)

If that does not work either you can connect the device via adb and use

adb push xxx.tflite /sdcard/Android/data/org.woheller69.whisper/files

https://github.com/woheller69/whisperIME/issues/1#issuecomment-2568760529