pipeline {
 agent any
 environment {
   PMD_VERSION = '6.55.0'
   PMD_DIR     = ".tools/pmd-bin-${PMD_VERSION}"
   PMD_ZIP     = ".tools/pmd-bin-${PMD_VERSION}.zip"
   SCA_OUT     = "pmd-report.xml"
 }
 stages {
   stage('Checkout') {
     steps { checkout scm }
   }
   stage('Install Prerequisites') {
     steps {
       sh '''
         set -e
         mkdir -p .tools
         if [ ! -x "${PMD_DIR}/bin/run.sh" ]; then
           echo "Downloading PMD ${PMD_VERSION}…"
           curl -fsSL -o "${PMD_ZIP}" "https://github.com/pmd/pmd/releases/download/pmd_releases/${PMD_VERSION}/pmd-bin-${PMD_VERSION}.zip"
           unzip -q -o "${PMD_ZIP}" -d .tools
         fi
         "${PMD_DIR}/bin/run.sh" pmd --version || true
         sf --version || npm install -g @salesforce/cli
       '''
     }
   }
   stage('Static Code Analysis') {
     steps {
       sh '''
         set -e
         "${PMD_DIR}/bin/run.sh" pmd \
           -d force-app/main/default/classes \
           -R rulesets/apex/quickstart.xml \
           -f xml -r "${SCA_OUT}" || true
         [ -s "${SCA_OUT}" ] || echo "<pmd></pmd>" > "${SCA_OUT}"
       '''
     }
   }
   stage('Upload SCA') {
     steps {
       archiveArtifacts artifacts: "${SCA_OUT}", fingerprint: true
     }
   }
   /* NEW: authenticate to Salesforce using JWT */
   stage('Auth: Salesforce (JWT)') {
     steps {
       withCredentials([
         file(credentialsId: 'salesforce_jwt_key',          variable: 'JWT_KEY'),
         string(credentialsId: 'salesforce_consumer_key',   variable: 'SF_CLIENT_ID'),
         string(credentialsId: 'salesforce_username',       variable: 'SF_USERNAME')
       ]) {
         sh '''
           set -e
           sf org login jwt \
             --client-id "$SF_CLIENT_ID" \
             --jwt-key-file "$JWT_KEY" \
             --username "$SF_USERNAME" \
             --instance-url https://login.salesforce.com
           sf org display --target-org "$SF_USERNAME" || true
         '''
       }
     }
   }
   /* NEW: deploy using your manifest */
   stage('Deploy to Salesforce') {
     steps {
       withCredentials([string(credentialsId: 'salesforce_username', variable: 'SF_USERNAME')]) {
         sh 'sf project deploy start --manifest manifest/package.xml --target-org "$SF_USERNAME"'
       }
     }
   }
 }
}