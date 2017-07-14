- Check dependencies: `mvn dependency:tree -Dverbose`
  1. Check [IPZilla](https://dev.eclipse.org/ipzilla/)
  2. If necessary, create CQ via https://portal.eclipse.org
- Start a release: See https://www.eclipse.org/projects/handbook/#release
- Pull-Request: If more than 1000 LOC:
  1. Convert commit of PR to a patch: `git format-patch -1 COMMITID`
  1. Or [ZIP all differences](https://stackoverflow.com/a/20686113/873282):
     `git archive -o patch.zip a9359f9 $(git diff --name-only a9359f9^..a9359f9)`
  2. Create CQ via https://portal.eclipse.org

## Resources

- [Eclipse Foundation Inc., Due Diligence Process](https://www.eclipse.org/legal/EclipseLegalProcessPoster.pdf)
- [SOA PMC Mailinglist Archives](https://dev.eclipse.org/mhonarc/lists/soa-pmc/)
