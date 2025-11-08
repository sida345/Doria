# Doria

**Doria** is an iOS application that allows users to inject a custom `dylib` and framework into an IPA file.  
It enables modifying existing IPA packages by embedding additional code before installation, while preserving the original app structure and Info.plist.

---

# Features

- Inject a user-provided `.dylib` into an IPA file  
- Embed a framework (e.g., CydiaSubstrate) into IPA  
- Preserve the original IPA structure and metadata  
- Save the modified IPA to the Files app  
- Works on non-jailbroken devices  
- Compatible with iOS 13.0 and later

  ---

# How it works
  
- User selects an IPA file to modify.
-	User provides a .dylib and optionally a framework.
-	Doria injects the files into the IPA package while preserving the original structure.
-	The modified IPA is saved to the Files app for installation.
-	Users can sign the IPA with their own certificate before installation.

  ---

# License

- This project is licensed under the MIT License.
You are free to use, modify, and distribute this software with proper attribution.
