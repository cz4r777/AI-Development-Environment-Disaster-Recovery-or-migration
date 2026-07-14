# AI-Development-Environment-Disaster-Recovery-or-migration
How to restore an AI Engineering environment after critical system failure or migration 

How to Rebuild Your Engineering Enviroment for Claude and ChatGPT OPENAI

Firstly Restore all the data points before running any of the apps

######################################################################

:: ===== KILL CLAUDE FIRST (run before any copying) =====
taskkill /F /IM Claude.exe /T
taskkill /F /IM coworkd.exe /T

:: ===== 1. Cowork sessions + Desktop config (includes rootfs.vhdx) =====
robocopy "h:\Users\z\AppData\Roaming\Claude" "\Users\z\AppData\Roaming\Claude" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 2. Cowork outputs folder =====
robocopy "h:\Users\z\.claude" "c:\users\z\.claude" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 3. Legacy outputs (Documents\Claude) =====
robocopy "h:\Users\z\Documents\Claude" "%USERPROFILE%\Documents\Claude" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 4. Claude Code folder =====
robocopy "h:\Users\z\.claude" "c:\users\z\.claude" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 5. Claude Code global config =====
copy /Y "h:\Users\z\.claude.json" "c:\Users\z\.claude.json"
#######################################################################
VS Code

restore the project files back to the original location and then boot VSCODE and the histories will recover

if the dont you can find them and re-import them

:: ===== 6. Desktop to Desktop =====
robocopy "h:\Users\z\Desktop\code" "%USERPROFILE%\Desktop\code" /E /XJ /Z /R:2 /W:2 /ETA


##################################################################
:: ===== KILL CHATGPT FIRST =====
taskkill /F /IM ChatGPT.exe /T

:: ===== 1. ChatGPT desktop app data (settings, local cache) =====
robocopy "G:\Users\z\AppData\Roaming\ChatGPT" "%APPDATA%\ChatGPT" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 2. Local app state (some installs use Local instead of Roaming) =====
robocopy "G:\Users\z\AppData\Local\ChatGPT" "%LOCALAPPDATA%\ChatGPT" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 3. Microsoft Store version of the app (if installed from Store) =====
robocopy "G:\Users\z\AppData\Local\Packages\OpenAI.ChatGPT-Desktop_2p2nqsd0c76g0" "%LOCALAPPDATA%\Packages\OpenAI.ChatGPT-Desktop_2p2nqsd0c76g0" /E /XJ /Z /R:2 /W:2 /ETA

:: ===== 4. Codex CLI (OpenAI's Claude-Code equivalent - sessions, config) =====
robocopy "G:\Users\z\.codex" "%USERPROFILE%\.codex" /E /XJ /Z /R:2 /W:2 /ETA


#############################################################################

:: ===== 6. OpenAI Codex / GPT global config and state =====
robocopy "H:\Users\z\.codex" "$env:USERPROFILE\.codex" /E /IS /IT /XJ /ZB /COPY:DAT /DCOPY:DAT /R:2 /W:2 /ETA

:: ===== 7. Install or update OpenAI Codex CLI =====
npm install -g @openai/codex@latest

:: ===== 8. Install OpenAI Codex VS Code extension =====
code --install-extension openai.chatgpt --force

:: ===== 9. Verify Codex installation =====
codex --version
codex mcp list

:: ===== 10. Re-authenticate only if restored login fails =====
:: codex login

robocopy "H:\Users\z\AppData\Local\Codex" "$env:LOCALAPPDATA\Codex" /E /IS /IT /XJ /ZB /COPY:DAT /DCOPY:DAT /R:2 /W:2

robocopy "H:\Users\z\AppData\Local\OpenAI" "c:\Users\z\AppData\Local\OpenAI" /E /IS /IT /XJ /ZB /COPY:DAT /DCOPY:DAT /R:2 /W:2

robocopy "H:\Users\z\AppData\Roaming\Codex" "c:\Users\z\AppData\Roaming\Codex" /E /IS /IT /XJ /ZB /COPY:DAT /DCOPY:DAT /R:2 /W:2

robocopy "H:\Users\z\AppData\Local\Packages\OpenAI.Codex_2p2nqsd0c76g0" "c:\Users\z\AppData\Local\Packages\OpenAI.Codex_2p2nqsd0c76g0" /E /IS /IT /XJ /ZB /COPY:DAT /DCOPY:DAT /R:2 /W:2

robocopy "H:\Users\z\AppData\Local\Packages\OpenAI.ChatGPT-Desktop_2p2nqsd0c76g0" "c:\Users\z\AppData\Local\Packages\\OpenAI.ChatGPT-Desktop_2p2nqsd0c76g0" /E /IS /IT /XJ /ZB /COPY:DAT /DCOPY:DAT /R:2 /W:2
