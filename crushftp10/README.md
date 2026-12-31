<img src="https://raw.githubusercontent.com/MarkusMcNugen/docker-templates/master/crushftp10/crushftp.png" alt="CrushFTP" width="96">

# Unraid template: CrushFTP

CrushMFT 27 or CrushFTP 11 in one container. The first start downloads the version chosen in the template into the Config folder, CrushMFT 27 by default, and each later start updates it to the vendor's newest build of that version. CrushFTP 10 cannot be downloaded any more, because its vendor removed it: a Config folder that already has it still starts, and a new one needs your own copy of `CrushFTP10.zip`. The first administrator's password is in `admin-password.txt` in the Config folder.

- Image: [markusmcnugen/crushftp](https://hub.docker.com/r/markusmcnugen/crushftp) on Docker Hub
- Source and documentation: [MarkusMcNugen/docker-CrushFTP](https://github.com/MarkusMcNugen/docker-CrushFTP)
- Support: [the Unraid forum thread](https://forums.unraid.net/topic/69152-support-markusmcnugens-docker-repository/)
