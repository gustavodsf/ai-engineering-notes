"It's a two-day thing." It turned into two weeks.

Who hasn't been there? I watched a video by Elemar Jr about coupling and cohesion that explains exactly why. The example is a discount coupon on a course platform. The rule is simple, but it touched five places, and only two of them had to do with the coupon.

What changed how I look at it is that coupling comes in more than one kind. Elemar proposes five.

1. Structural: one piece of code calls another. The compiler warns you.
2. Data: two places read the same table. Nobody warns you.
3. Behavioral: you depend on an assumption, like "course price = amount paid". It's usually discovered in production.
4. Temporal: one service needs the other up, at the same time.
5. Deployment: you change a line of text, and everything ships together.

Putting a queue in the middle takes the temporal coupling down, but the data coupling stays the same size. So the question that helps is "coupled in what?".

I've been through this on a legacy system I developed for the Brazilian Navy. We were focused on shipping the feature instead of improving how the project was organized, which would have let us move forward with more quality. It's a point we have to watch today, because AI can amplify the problems we already have.

The practical tip I liked most is that the git history shows the real coupling, the one the diagram doesn't show. Files that often change together are coupled, with or without an arrow on the diagram.
git log --since="6 months ago" --name-only --format="@%h" | awk '/^@/{n=0;next} NF{f[n++]=$0; for(i=0;i<n-1;i++) p[f[i]" | "f[n-1]]++} END{for(k in p) print p[k], k}' | sort -rn | head -20

And the counterpoint is that decoupling too early also costs. It's only worth paying for when the coupling is strong, the parts are far apart and they change a lot.

Video link in the comments.

#SoftwareArchitecture #SoftwareEngineering

---

## Primeiro comentário

Video: https://www.youtube.com/watch?v=H5uaRt1n8ew

Article on dev.to: https://dev.to/gustavodsf/coupling-and-cohesion-and-why-a-two-day-change-can-take-two-weeks-14h0
