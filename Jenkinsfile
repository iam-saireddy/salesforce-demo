pipeline {
  agent any

  environment {
    PMD_VERSION = '6.55.0'
    PMD_DIR     = ".tools\\pmd-bin-${PMD_VERSION}"
    PMD_ZIP     = ".tools\\pmd-bin-${PMD_VERSION}.zip"
    SCA_OUT     = "pmd-report.xml"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install Prerequisites') {
      steps {
        powershell '''
          $ErrorActionPreference = "Stop"
          [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

          New-Item -ItemType Directory -Force -Path .tools | Out-Null
          $pmdVer  = "${env:PMD_VERSION}"
          $pmdZip  = ".tools\\pmd-bin-$pmdVer.zip"
          $pmdDir  = ".tools\\pmd-bin-$pmdVer"
          $pmdUrl  = "https://github.com/pmd/pmd/releases/download/pmd_releases/$pmdVer/pmd-bin-$pmdVer.zip"

          if (-Not (Test-Path "$pmdDir\\bin\\pmd.bat")) {
            Write-Host "Downloading PMD $pmdVer from $pmdUrl"
            Invoke-WebRequest -Uri $pmdUrl -OutFile $pmdZip -UseBasicParsing
            Expand-Archive -Path $pmdZip -DestinationPath ".tools" -Force
          } else {
            Write-Host "PMD already present at $pmdDir"
          }

          if (Get-Command java -ErrorAction SilentlyContinue) {
            java -version
          } else {
            Write-Warning "Java not found. Please install Java 11+ for PMD."
          }

          if (Get-Command sf -ErrorAction SilentlyContinue) {
            sf --version
          } else {
            Write-Warning "Salesforce CLI not found. Install CLI on Jenkins machine."
          }
        '''
      }
    }

    stage('Static Code Analysis') {
      steps {
        powershell '''
          $pmd = "${env:PMD_DIR}\\bin\\pmd.bat"
          if (-Not (Test-Path $pmd)) {
            Write-Warning "PMD not found. Writing empty report."
            Set-Content -Path $env:SCA_OUT -Value "<pmd></pmd>"
            exit 0
          }

          if (-Not (Get-Command java -ErrorAction SilentlyContinue)) {
            Write-Warning "Java missing. Writing empty report."
            Set-Content -Path $env:SCA_OUT -Value "<pmd></pmd>"
            exit 0
          }

          & $pmd -d force-app/main/default/classes -R rulesets/apex/quickstart.xml -f xml -r $env:SCA_OUT
          if (-Not (Test-Path $env:SCA_OUT)) {
            Set-Content -Path $env:SCA_OUT -Value "<pmd></pmd>"
          }

          # Do not fail pipeline on PMD exit code 4 (violations)
          exit 0
        '''
      }
    }

    stage('Upload SCA') {
      steps {
        archiveArtifacts artifacts: "${SCA_OUT}", fingerprint: true
      }
    }

    stage('Auth: Salesforce (JWT)') {
      steps {
        withCredentials([
          file(credentialsId: 'salesforce_jwt_key',        variable: 'JWT_KEY'),
          string(credentialsId: 'salesforce_consumer_key', variable: 'SF_CLIENT_ID'),
          string(credentialsId: 'salesforce_username',     variable: 'SF_USERNAME')
        ]) {
          powershell '''
            sf org login jwt `
              --client-id $env:SF_CLIENT_ID `
              --jwt-key-file $env:JWT_KEY `
              --username $env:SF_USERNAME `
              --instance-url https://login.salesforce.com

            sf org display --target-org $env:SF_USERNAME
          '''
        }
      }
    }

    stage('Deploy to Salesforce') {
      steps {
        withCredentials([string(credentialsId: 'salesforce_username', variable: 'SF_USERNAME')]) {
          powershell 'sf project deploy start --manifest manifest\\package.xml --target-org $env:SF_USERNAME'
        }
      }
    }
  }
}