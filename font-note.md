# SF Mono Font Setup Guide for Windows 11 & VS Code

If you reset your Windows system, you can use either the **AI Prompt** below to have an AI assistant automate this for you, or run the **Manual PowerShell Script** yourself.

---

## 🤖 AI Assistant Prompt
Copy and paste the prompt below to any advanced coding assistant (like Gemini or Antigravity) to automate the setup:

```text
Please write a complete, copy-pasteable PowerShell script to automate downloading and installing the SF Mono font on Windows 11, then updating VS Code.

The script must run with Administrator privileges and do the following:
1. Download the clean, community-hosted zip file of the SF Mono font from: https://github.com/bahmanworld/San-Francisco-Mono/archive/refs/heads/master.zip
2. Extract the .otf font files to a temporary folder in $env:TEMP.
3. Move the fonts to 'C:\Windows\Fonts' and register them cleanly in the Windows Registry (HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts) using the correct font family metadata so they are installed "for all users".
4. Notify the active Windows GDI session of the new fonts using AddFontResourceW and PostMessage (WM_FONTCHANGE) so they load instantly without a system reboot.
5. Locate the VS Code 'settings.json' file (typically at "$env:APPDATA\Code\User\settings.json") and update/add the "editor.fontFamily" key to exactly: "'SF Mono', monospace". Ensure it uses a robust regex that handles any existing escaped quotes or comments gracefully.

Once you have written the script, please create the file and run it directly on my system.
```

---

## 💻 Manual PowerShell Script
Alternatively, you can run this script manually.

### Execution Instructions:
1. Open **PowerShell** as **Administrator**.
2. Run the following command to allow script execution for the current session:
   ```powershell
   Set-ExecutionPolicy Bypass -Scope Process -Force
   ```
3. Paste and run the script below:

```powershell
# Ensure the script is running with Administrator privileges
$isAdmin = ([System.Security.Principal.WindowsPrincipal][System.Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([System.Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $isAdmin) {
    if ($PSCommandPath) {
        Write-Host "Elevating privileges to Administrator..." -ForegroundColor Yellow
        Start-Process powershell -ArgumentList "-NoProfile -ExecutionPolicy Bypass -File `"$PSCommandPath`"" -Verb RunAs
        Exit
    } else {
        Write-Error "This script must be run in an elevated PowerShell session (Run as Administrator)."
        Exit
    }
}

# Define Win32 API calls to notify Windows of font installation without rebooting
$gdiType = [System.Management.Automation.PSTypeName]"Win32.Gdi32Fonts"
if (-not $gdiType.Type) {
    try {
        Add-Type -MemberDefinition @"
            [DllImport("gdi32.dll", CharSet = CharSet.Unicode)]
            public static extern int AddFontResourceW(string lpszFilename);
"@ -Name "Gdi32Fonts" -Namespace "Win32" -ErrorAction SilentlyContinue
    } catch {}
}

$userType = [System.Management.Automation.PSTypeName]"Win32.User32Fonts"
if (-not $userType.Type) {
    try {
        Add-Type -MemberDefinition @"
            [DllImport("user32.dll", CharSet = CharSet.Auto)]
            public static extern bool PostMessage(IntPtr hWnd, uint Msg, IntPtr wParam, IntPtr lParam);
"@ -Name "User32Fonts" -Namespace "Win32" -ErrorAction SilentlyContinue
    } catch {}
}

# Helper function to extract the full font name from the file metadata for registry registration.
function Get-FontRegistryName {
    param (
        [string]$fontPath
    )
    try {
        Add-Type -AssemblyName PresentationCore -ErrorAction Stop
        $fileUri = [System.Uri]::new($fontPath)
        $glyphTypeface = [System.Windows.Media.GlyphTypeface]::new($fileUri)
        $culture = [System.Globalization.CultureInfo]::GetCultureInfo("en-US")
        
        $familyName = $glyphTypeface.Win32FamilyNames[$culture]
        if (-not $familyName) {
            $familyName = $glyphTypeface.Win32FamilyNames.Values | Select-Object -First 1
        }
        
        $faceName = $glyphTypeface.Win32FaceNames[$culture]
        if (-not $faceName) {
            $faceName = $glyphTypeface.Win32FaceNames.Values | Select-Object -First 1
        }
        
        if ($faceName -and $faceName -ne "Regular") {
            $fullName = "$familyName $faceName"
        } else {
            $fullName = $familyName
        }
        
        $extension = [System.IO.Path]::GetExtension($fontPath).ToLower()
        $typeSuffix = if ($extension -eq ".otf") { " (OpenType)" } else { " (TrueType)" }
        
        return "$fullName$typeSuffix"
    } catch {
        $fileNameWithoutExt = [System.IO.Path]::GetFileNameWithoutExtension($fontPath)
        $extension = [System.IO.Path]::GetExtension($fontPath).ToLower()
        $typeSuffix = if ($extension -eq ".otf") { " (OpenType)" } else { " (TrueType)" }
        return "$fileNameWithoutExt$typeSuffix"
    }
}

# Setup temporary workspace and download SF Mono Font
$tempDir = Join-Path $env:TEMP "SFMonoInstall"
if (Test-Path $tempDir) {
    Remove-Item $tempDir -Recurse -Force -ErrorAction SilentlyContinue
}
$null = New-Item -ItemType Directory -Path $tempDir

# Community-hosted repository containing clean, original Apple SF Mono font files
$zipUrl = "https://github.com/bahmanworld/San-Francisco-Mono/archive/refs/heads/master.zip"
$zipPath = Join-Path $tempDir "SFMono.zip"

Write-Host "Downloading SF Mono font zip from: $zipUrl" -ForegroundColor Cyan
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12 -bor [Net.SecurityProtocolType]::Tls13
Invoke-WebRequest -Uri $zipUrl -OutFile $zipPath -UseBasicParsing

# Extract the ZIP archive
Write-Host "Extracting ZIP archive..." -ForegroundColor Cyan
$extractPath = Join-Path $tempDir "Extracted"
Expand-Archive -Path $zipPath -DestinationPath $extractPath -Force

# Search for font files recursively
$fontFiles = Get-ChildItem -Path $extractPath -Filter *.* -Recurse | Where-Object { $_.Extension -match "\.(otf|ttf)$" }
Write-Host "Found $($fontFiles.Count) font file(s) to install." -ForegroundColor Green

# Move fonts to C:\Windows\Fonts and register in HKLM
$systemFontsFolder = Join-Path $env:SystemRoot "Fonts"
$registryPath = "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Fonts"

foreach ($fontFile in $fontFiles) {
    $destinationPath = Join-Path $systemFontsFolder $fontFile.Name
    Write-Host "Installing: $($fontFile.Name)" -ForegroundColor Cyan
    try {
        Copy-Item -Path $fontFile.FullName -Destination $destinationPath -Force -ErrorAction Stop
    } catch {
        Write-Warning "Could not copy $($fontFile.Name) to fonts folder. Skipping..."
        continue
    }
    
    $registryName = Get-FontRegistryName -fontPath $destinationPath
    Set-ItemProperty -Path $registryPath -Name $registryName -Value $fontFile.Name -Type String
    
    if ($GdiType.Type) {
        [void][Win32.Gdi32Fonts]::AddFontResourceW($destinationPath)
    }
}

# Broadcast font change message to all active windows
if ($UserType.Type) {
    $HWND_BROADCAST = [IntPtr]0xffff
    $WM_FONTCHANGE = 0x001d
    [void][Win32.User32Fonts]::PostMessage($HWND_BROADCAST, $WM_FONTCHANGE, [IntPtr]::Zero, [IntPtr]::Zero)
}
Write-Host "Fonts successfully registered and Windows GDI notified." -ForegroundColor Green

# Locate and update VS Code settings.json
$settingsDir = Join-Path $env:APPDATA "Code\User"
$settingsPath = Join-Path $settingsDir "settings.json"
$targetFontFamily = "'SF Mono', monospace"

if (-not (Test-Path $settingsDir)) {
    $null = New-Item -ItemType Directory -Path $settingsDir -Force
}

if (Test-Path $settingsPath) {
    $settingsContent = Get-Content -Path $settingsPath -Raw
    $keyPattern = '"editor\.fontFamily"\s*:'
    
    if ($settingsContent -match $keyPattern) {
        Write-Host "Updating editor.fontFamily in settings.json..." -ForegroundColor Cyan
        $replacePattern = '("editor\.fontFamily"\s*:\s*)"([^"\\]|\\.)*"'
        $settingsContent = [regex]::Replace($settingsContent, $replacePattern, ('${1}"' + $targetFontFamily + '"'))
    } else {
        Write-Host "Adding editor.fontFamily to settings.json..." -ForegroundColor Cyan
        $cleanJson = $settingsContent -replace '(?m)(?<=^([^"]|"[^"]*")*)//.*', '' -replace '(?ms)/\*.*?\*/', ''
        try {
            $jsonObject = ConvertFrom-Json $cleanJson
            if ($null -eq $jsonObject) {
                $jsonObject = [ordered]@{ "editor.fontFamily" = $targetFontFamily }
            } else {
                $jsonObject | Add-Member -MemberType NoteProperty -Name "editor.fontFamily" -Value $targetFontFamily -Force
            }
            $settingsContent = ConvertTo-Json $jsonObject -Depth 100
        } catch {
            $settingsContent = $settingsContent -replace '(?s)^\s*\{', "{`n  `"editor.fontFamily`": `"$targetFontFamily`","
        }
    }
} else {
    Write-Host "Creating new settings.json..." -ForegroundColor Cyan
    $jsonObject = [ordered]@{ "editor.fontFamily" = $targetFontFamily }
    $settingsContent = ConvertTo-Json $jsonObject -Depth 100
}

Set-Content -Path $settingsPath -Value $settingsContent -Encoding utf8
Write-Host "VS Code settings.json updated successfully." -ForegroundColor Green

# Cleanup temporary files
Write-Host "Cleaning up temporary files..." -ForegroundColor Gray
Remove-Item $tempDir -Recurse -Force -ErrorAction SilentlyContinue

Write-Host "Setup complete! Please restart VS Code." -ForegroundColor Green
```
