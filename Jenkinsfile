@Library('security') _

securityPipeline(
    project: 'wadjet',                         // the name in Coverity, Black Duck and SRM
    version: '{BRANCH}',                       // the version or branch in all of them

    pod    : [buildImage: 'python:3.12'],      // the server needs Python 3.12 or newer

    // Install the packages, then write the exact versions to requirements.txt.
    // Black Duck and Trivy read that file, because pyproject.toml has only version ranges.
    build  : [command: '''
        python3 -m venv "$HOME/venv"
        "$HOME/venv/bin/pip" install --quiet ./schema ./server "./agent[scanners]"
        "$HOME/venv/bin/pip" freeze > "$HOME/all-packages.txt"
        grep -v '^wadjet-' "$HOME/all-packages.txt" > requirements.txt
    '''],

    // Python needs no COVERITY_BUILD_COMMAND: Coverity reads the .py files directly.
    // The excluded folders hold test samples that are vulnerable on purpose. For Coverity, see coverity.yaml.
    tools  :
    [
        coverity : [gate: false],
        blackduckSource : [gate: false, options: [
            DETECT_EXTRA_ARGS: '--detect.python.path=/home/jenkins/agent/venv/bin/python ' +
                               '--detect.pip.path=/home/jenkins/agent/venv/bin/pip ' +
                               '--detect.excluded.directories=agent/fixtures,tests/sample_projects']],
        trivySource    : [ gate: false , options: [
            TRIVY_FAIL_ON   : 'CRITICAL,HIGH',
            TRIVY_EXTRA_ARGS: '--skip-dirs agent/fixtures --skip-dirs tests/sample_projects']],
        blackduckImage : [gate: false],
        trivyImage     : [gate: false]
    ]

)
