as of this writing (18-May-2020), I have not been maintaining the cross section (XS) repository particularly well, mainly because I forgot it existed. Fortunately, it does not change very often, so a merge of versions was not difficult.

The local version of the XS SVN repository is currently:

```
% pwd
/nas/project/rc/rc1/xs_files_local_version
% ls -ltr
total 96
drwxr-sr-x. 3 rpernak rc 22528 Mar 28  2017 xs
-rw-r--r--. 1 rpernak rc  1765 Mar 28  2017 README.release_notes
-rwxr-xr-x. 1 rpernak rc  7541 Jun 17  2019 FSCDXS
```

But things have changed since 2017 since we have had an [LBLRTM release](https://github.com/AER-RC/LBLRTM/wiki/What's-New)(v12.9). The biggest change is the addition of the BrO database, which was requested for the [ABSCO project](https://github.com/ReFRACtor/ABSCO). Some smaller edits were necessary for the RFMIP project, which was mainly dealing with aliases for some of the halocarbons that were used (I believe CCl<sub>2</sub>FCH<sub>3</sub> and CH<sub>3</sub>CClF<sub>2</sub>) -- we changed the capital Ls in Cl to lower case ones. These changes are captured in the `FSCDXS` file in the local version, which is why the time stamp is in 2019.

For the LBLRTM v12.9 release, we have kept the changes to aliases and added BrO to the full database:

```
% pwd
/nas/project/rc_static/models/aer_line_parameters/AER_line_files/aer_v_3.7/xs_files
% ls -ltr
total 96
-rw-rw-r--. 1 rpernak blue  1897 Aug 22  2019 README.release_notes
drwxrwxr-x. 2 rpernak blue 22528 Jan 29 12:30 xs
-rwxrwxr-x. 1 rpernak blue  7681 Jan 29 12:30 FSCDXS
% diff FSCDXS $LOCAL_XS/FSCDXS 
3,4d2
< BRO       26106.467034918.69201.44604939    1          N    xs/BROAT1
< BRO       25927.025034973.06801.92797165    1          N    xs/BROBT1
```

so the latest version is consistent with 