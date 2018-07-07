- Check dependencies: `mvn compile dependency:tree -Dverbose`. You need to add `compile`, because otherwise old versions are taken. See https://stackoverflow.com/a/1905927/873282.
  1. Check [IPZilla](https://dev.eclipse.org/ipzilla/)
  2. If necessary, create CQ via https://portal.eclipse.org
     - > With respect to Angular being a large codebase, if all components you require originate from Angular itself (one origin), you may attach all components to one CQ as separate attachments).  
- Start a release: See https://www.eclipse.org/projects/handbook/#release
- Pull-Request: If more than 1000 LOC:
  1. `git fetch origin`
  2. Convert commit of PR to a patch: `git format-patch -1 COMMITID`
  3. Or [ZIP all changes file a whole](https://stackoverflow.com/a/20686113/873282):
     `git archive -o patch.zip a9359f9 $(git diff --name-only a9359f9^..a9359f9)`
  4. Create CQ via https://portal.eclipse.org -> https://www.eclipse.org/projects/project.php?id=soa.winery&action=cq. During fileupload, ensure that you ticked `patch` in case you created a patch. This is very important for successful IP review. See [CQ 13801](https://dev.eclipse.org/ipzilla/show_bug.cgi?id=13801) for an example.
  5. Add comment `Filed COMMITID as [CQ NUMBER](LINK)` to the pull request.
  6. Add label `awaiting-cq-approval` to the pull request.

## Works-with / build-only / test-only

- http://wiki.eclipse.org/Development_Resources/IP/Test_and_Build_Dependencies
- Example: https://dev.eclipse.org/ipzilla/show_bug.cgi?id=12315 plus https://dev.eclipse.org/mhonarc/lists/soa-pmc/msg02043.html
- Test dependency tree: `mvn test dependency:tree -DskipTests=true` ([source](https://stackoverflow.com/a/20867713/873282))

## Double-Checks

- Check the output of https://www.eclipse.org/projects/tools/about.php?id=soa.winery

## Resources

- [The Eclipse IP Process in Eight Cartoons](https://www.eclipse.org/projects/dev_process/ip-process-in-cartoons.php)
- [Eclipse Foundation Inc., Due Diligence Process](https://www.eclipse.org/legal/EclipseLegalProcessPoster.pdf)
- [Eclipse Handbook](https://www.eclipse.org/projects/handbook/#ip-third-party)
- [SOA PMC Mailinglist Archives](https://dev.eclipse.org/mhonarc/lists/soa-pmc/)
