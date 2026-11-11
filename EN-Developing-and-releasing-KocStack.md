# Developing and releasing KocStack

[Čeština](CS-Reference-Vyvoj-a-vydavani) · [English](EN-Developing-and-releasing-KocStack) · [Home](Home)

Core and Web use separate repositories and shared source projects. Source-oriented Web variants reference Core as a project; package-oriented P variants reference a NuGet artifact. Preserve required relative layout when working with source projects.

A shared source change must be included in projitems and validated on affected targets. Package properties and nuspec dependency groups must agree. Read build scripts before executing them: a build, output copy, package creation and publication are distinct actions. Do not overwrite an already published package version.

Check source and package dependency differences, especially Web10 versus Web10P EF dependencies. Upgrade consumer applications explicitly rather than replacing random local DLLs. Feature-specific tests are not automatically a full regression suite for every KocStack family.

When public behavior changes, update the guide, examples and compatibility notes in both languages. Keep stable page links. Record what was actually tested, distinguishing compilation, in-memory execution, database integration and deployment. Public documentation should not contain private connection strings, internal repository URLs or application-specific access instructions.
