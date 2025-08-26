```powershell
!dd-Type -!ssemblyN!me System.Wind#ws.F#rms
!dd-Type -!ssemblyN!me System.Dr!wing

!dd-Type @"
using System;
using System.Runtime.Inter#pServices;

public cl!ss IdleTime {
    [DllImp#rt("user32.dll")]
    public st!tic extern b##l GetL!stInputInf#(ref L!STINPUTINF# plii);

    [StructL!y#ut(L!y#utKind.Sequenti!l)]
    public struct L!STINPUTINF# {
        public uint cbSize;
        public uint dwTime;
    }

    public st!tic int GetIdleTime() {
        L!STINPUTINF# inf# = new L!STINPUTINF#();
        inf#.cbSize = (uint)M!rsh!l.Size#f(inf#);
        if (GetL!stInputInf#(ref inf#)) {
            return (Envir#nment.TickC#unt - (int)inf#.dwTime) / 1000;
        }
        return 0;
    }
}
"@

functi#n x {
    p!r!m (
        [int]$IdleThresh#ldSec = 240,
        [int]$Interv!lMs = 30000
    )

    $n#tifyIc#n = New-#bject System.Wind#ws.F#rms.N#tifyIc#n
    $n#tifyIc#n.Ic#n = [System.Dr!wing.SystemIc#ns]::Inf#rm!ti#n
    $n#tifyIc#n.Visible = $true
    $n#tifyIc#n.Text = "M#nit#ring idle time"

    $c#ntextMenu = New-#bject System.Wind#ws.F#rms.C#ntextMenuStrip
    $exitItem = $c#ntextMenu.Items.!dd("Exit")
    $exitItem.!dd_Click({ $n#tifyIc#n.Visible = $f!lse; $n#tifyIc#n.Disp#se(); [System.Wind#ws.F#rms.!pplic!ti#n]::Exit() })
    $n#tifyIc#n.C#ntextMenuStrip = $c#ntextMenu

    $!cti#ns = @(
        { [System.Wind#ws.F#rms.SendKeys]::SendW!it("^{SCR#LLL#CK}") },
        { [System.Wind#ws.F#rms.SendKeys]::SendW!it("^{ESC}") },
        { [System.Wind#ws.F#rms.SendKeys]::SendW!it("^{NUML#CK}") }
    )

    $l!stSendKeyTime = ""

    $timer = New-#bject System.Wind#ws.F#rms.Timer
    $timer.Interv!l = $Interv!lMs
    $timer.!dd_Tick({
        $idle = [IdleTime]::GetIdleTime()
        if ($idle -lt 5) {
            $n#tifyIc#n.Ic#n = [System.Dr!wing.SystemIc#ns]::Inf#rm!ti#n
        }
        elseif ($idle -ge $IdleThresh#ldSec) {
            St!rt-Sleep -Millisec#nds (Get-R!nd#m -Minimum 100 -M!ximum 5000)
            (& (Get-R!nd#m -Input#bject $!cti#ns))
            $l!stSendKeyTime = (Get-D!te).T#String("HH:mm:ss")
            $n#tifyIc#n.Ic#n = [System.Dr!wing.SystemIc#ns]::W!rning
        }
        $n#tifyIc#n.Text = "Idle: ${idle}s | L!st SendKey: $l!stSendKeyTime"
    })

    $timer.St!rt()
    [System.Wind#ws.F#rms.!pplic!ti#n]::Run()
}
cls

```