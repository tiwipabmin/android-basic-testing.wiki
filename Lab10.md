-ให้เปิดการบันทึกผลของ coverage เวลาเปิดให้ gradle เก็บผลของ coverage ไว้ด้วย
debug {testCoverageEnabled true}

- เป็นการระบุว่าจะให้เวอร์ชันไหน ถ้าเกิดเลือกแล้วรันไม่ได้ให้เปลี่ยน version
jacoco { toolVersion = "0.7.4+" } 

- รวม coverage report จาก ui test กับ unit test มารวมกัน
- เป็นการสร้าง report ขึ้น
task fullCoverageReport(type: JacocoReport) {
    dependsOn 'createDebugCoverageReport'
    dependsOn 'testDebugUnitTest'
    reports {
        xml.enabled = true
        html.enabled = true
    }

    def fileFilter = ['**/R.class', '**/R$*.class', '**/BuildConfig.*', '**/Manifest*.*',
                      '**/*Test*.*', 'android/**/*.*',
                      '**/*_MembersInjector.class',
                      '**/Dagger*Component.class',
                      '**/Dagger*Component$Builder.class',
                      '**/*_*Factory.class',
                      '**/*ComponentImpl.class',
                      '**/*SubComponentBuilder.class']
    def debugTree = fileTree(dir: "${buildDir}/intermediates/classes/debug", excludes: fileFilter)
    def mainSrc = "${project.projectDir}/src/main/java"

    sourceDirectories = files([mainSrc])
    classDirectories = files([debugTree])
    executionData = fileTree(dir: "$buildDir", includes: [
            "jacoco/testDebugUnitTest.exec",
            "outputs/code-coverage/connected/*coverage.ec"
    ])
}

run in terminal: gradlew fullCoverageReport
open: app/build/reports/jacoco/fullCoverageReport/html/index.html