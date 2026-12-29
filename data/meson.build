install_data(
    'orbylis.urls',
    install_dir: sysconfdir / 'debuginfod'
)
install_data(
    'orbylis-debuginfod.sh',
    install_dir: sysconfdir / 'profile.d'
)
unit_dir = prefix / 'lib' / 'systemd' / 'system'
install_data('orbylis-debuginfod.socket', install_dir: unit_dir)
configure_file(
    input: 'orbylis-debuginfod.service.in',
    output: 'orbylis-debuginfod.service',
    configuration: {'libexecdir': libexecdir},
    install_dir: unit_dir
)
