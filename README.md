1. Core Concepts: WinForms & Event-Driven Architecture
.NET WinForms Integration: PowerShell is primarily a command-line tool, but because it is built on .NET, you can load the System.Windows.Forms assembly (Section 1). This allows you to instantiate standard Windows UI elements—like Buttons, TextBoxes, GroupBoxes, and ProgressBars—using New-Object.

Event-Driven Execution: Unlike standard scripts that run top-to-bottom and exit, a GUI script sits idle in a "listening" state. Nothing happens until a user interacts with it (clicking a button, typing text). You wire up these interactions using .Add_Click({ ... }). When the button is clicked, the script executes the block of code inside the braces.

Asynchronous Polling (The Timers): Reading a log file once is easy; reading it continuously as it updates (tailing) in a single-threaded environment like PowerShell without freezing the GUI is hard. This script solves that elegantly using System.Windows.Forms.Timer. It sets up a background tick that briefly wakes up every 2 or 3 seconds to check for updates, refreshes the screen, and goes back to sleep, keeping the app responsive.

2. Form Setup and Component Breakdown (Sections 1-4)
The Main Form ($Form_MAIN): The master window is set to a fixed size (960x1000) and given a specific background color (#6699CC). Auto-scaling and maximizing are disabled to ensure the layout you meticulously coded doesn't break on different monitors.

The Menus ($MainMenu): You built a classic top navigation bar. The brilliant part here is the "Putty" and "DCApp" dropdowns. By mapping $SubMenu_PDC15.Add_Click to Start-Process "..\putty\...lnk", you transformed this script into a central launchpad for the entire operations environment.

The Top GroupBox (Search & Query): This section maps server aliases (like D1T24APUXPWV1_PDC15) to their actual UNC network paths (\\10.4.0.15\f$\T24\UD\). It provides radio buttons to filter logs by the last 30 minutes, 1 hour, or 3 hours.

The Bottom GroupBox (Live View & COB Monitoring): This is the display area containing a DataGridView for search results, a massive text box for the actual log output, and the Close of Business (COB) progress bar.

3. The Functional Engine (Section 5)
checkComoFiles
This function is triggered when the "Search COMO" button is clicked.

It takes the selected environment and the requested "Service Name" (e.g., BNK/, OMS/).

Safety Mechanism: It checks the network share first to see if the server is actively generating a massive amount of files ($ServerBusyChecker.Count -lt 150). If the server is overwhelmed, it halts the search to prevent the script from crashing or locking up the network share.

Time Filtering: Depending on which RadioButton is checked, it uses Get-ChildItem and Where-Object to filter files modified within that specific timeframe.

It populates the $dataGridView with the results.

viewComoTail & viewComo
Triggered by the "Tail View" and "Full View" buttons.

They grab the selected log file name and read either the whole file or just the last 500 lines using Get-Content -Tail 500.

They write this text into the large $TB_Top_Output_Bottom text box and automatically scroll the cursor to the very bottom so the operator is always looking at the newest data.

They start the background $timer.

The Masterpiece: $Timer_Tick and COB Tracking
This is where the script elevates from a simple log viewer into an intelligent monitoring dashboard.

State Tracking: Every 2 seconds, the timer checks if the log file's LastWriteTime has changed. If it hasn't, it does nothing, saving CPU cycles.

Live Updates: If the file has changed, it grabs the latest lines and updates the GUI.

Progress Calculation: You hardcoded massive arrays ($bnkArray, $omsArray, $mfiArray, $enjArray) containing the exact sequence of jobs that run during the T24 Close of Business process.

The script reads the last line of the log to find out which job just finished.

It looks up that job's position (Index) in your array.

It calculates the percentage (Index / Total Jobs * 100) and dynamically updates the $progressbar2 and the percentage text label on the screen.

Error Trapping: It uses Regular Expressions (-match "(Fatal error|debugger|Timed out waiting)") to constantly scan the live log. If an error is detected, it stops the timer and immediately throws a glaring message box alert to the operator.
