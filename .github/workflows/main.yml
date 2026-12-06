nombre: RDP 

en: 
  workflow_dispatch: 

trabajos: 
  secure-rdp: 
    se ejecuta en: windows-latest 
    minutos de tiempo de espera: 3600 

    pasos: 
      - nombre: Configurar la configuración principal de RDP 
        ejecutar: | 
          # Habilitar Escritorio remoto y deshabilitar la autenticación de nivel de red (si es necesario) 
          Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' ` 
                             -Name "fDenyTSConnections" -Value 0 -Force 
          Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' ` 
                             -Name "UserAuthentication" -Value 0 -Force 
          Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' ` 
                             -Name "SecurityLayer" -Value 0 -Force 

          # Eliminar cualquier regla existente con el mismo nombre para evitar duplicaciones 
          netsh advfirewall firewall delete rule name="RDP-Tailscale" 
          
          # Para pruebas, permitir cualquier conexión entrante en el puerto 3389 
          netsh advfirewall firewall add rule nombre="RDP-Tailscale" ` 
            dir=in acción=permitir protocolo=TCP puerto local=3389 

          # (Opcional) Reinicie el servicio de Escritorio remoto para garantizar que los cambios surtan efecto 
          Restart-Service -Name TermService -Force 

      - nombre: Crear usuario RDP con contraseña segura 
        ejecutar: | 
          Add-Type -AssemblyName System.Security 
          $charSet = @{ 
              Upper = [char[]](65..90) # AZ 
              Lower = [char[]](97..122) # az 
              Number = [char[]](48..57) # 0-9 
              Special = ([char[]](33..47) + [char[]](58..64) + 
                         [char[]](91..96) + [char[]](123..126)) # Caracteres especiales 
          } 
          $rawPassword = @() 
          $rawPassword += $charSet.Upper | Get-Random -Count 4 
          $rawPassword += $charSet.Lower | Get-Random -Count 4 
          $rawPassword += $charSet.Number | Get-Random -Count 4 
          $rawPassword += $charSet.Special | Get-Random -Count 4 
          $password = -join ($rawPassword | Sort-Object { Get-Random }) 
          $securePass = ConvertTo-SecureString $password -AsPlainText -Force 
          New-LocalUser -Name "RDP" -Password $securePass -AccountNeverExpires 
          Add-LocalGroupMember -Group "Administrators" -Member "RDP" 
          Add-LocalGroupMember -Group "Remote Desktop Users" -Member "RDP"
          
          echo "RDP_CREDS=Usuario: RDP | Contraseña: $password" >> $env:GITHUB_ENV 
          
          if (-not (Get-LocalUser -Name "RDP")) { 
              Write-Error "Error al crear el usuario" 
              exit 1 
          } 
          
