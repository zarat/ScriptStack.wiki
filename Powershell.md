Powershell 7

```Powershell
# First add DLL into Powershell Session
# Add-Type -Path .\ScriptStack.dll -ErrorAction Stop

param(
    [Parameter(Mandatory=$true)]
    [string] $ScriptPath # absolute!
)

# macht aus relativen/PS-Paths einen echten Windows-Pfad
$ScriptPath = $ExecutionContext.SessionState.Path.GetUnresolvedProviderPathFromPSPath($ScriptPath)
# erzwinge absolut (falls jemand sowas wie "test.txt" gibt)
$ScriptPath = [System.IO.Path]::GetFullPath($ScriptPath)

# (damit LoadComponents stimmt)
$root = Split-Path -Parent $MyInvocation.MyCommand.Path

class PsHost : ScriptStack.Runtime.Host {
    
	[object] Invoke([string] $routine, [System.Collections.Generic.List[object]] $parameters) {
        if ($routine -eq "print") {
            Write-Host $parameters[0]
        }
        return $null
    }
	
}

try {
	
    $manager = [ScriptStack.Manager]::new()
    $manager.Optimize = $false
    $manager.Debug    = $false
	
    #$manager.LoadComponents($root)
	
    $manager.Register([ScriptStack.Runtime.Routine]::new([Type]$null, "print", [Type]$null))
    $script = [ScriptStack.Runtime.Script]::new($manager, $ScriptPath)
    $interpreter = [ScriptStack.Runtime.Interpreter]::new($script)
    $interpreter.Handler = [PsHost]::new()

    <#
    foreach ($i in $script.Executable.Runnable) {
        $tmp = "$($i.Address) :: $($i.OpCode)"
        if ($null -ne $i.First)  { $tmp += " - $($i.First.Value)"  }
        if ($null -ne $i.Second) { $tmp += " - $($i.Second.Value)" }
        Write-Host $tmp
    }
    #>

    while (-not $interpreter.Finished) {
        [void]$interpreter.Interpret()
    }

    "Finished: $($interpreter.Finished)"
    "Result/Stack (debug): " + ($interpreter | Format-List * | Out-String)
	
}
catch [ScriptStack.Runtime.ScriptStackException] {
    Write-Host ("Error: " + $_.Exception.MessageTrace)
}
```