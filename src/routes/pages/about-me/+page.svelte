<script>
    import SkillIcon from "$lib/components/SkillIcon.svelte";
</script>

<svelte:head>
    <title>About Me</title>
</svelte:head>

<article>
    <section>
        <h1>About me</h1>
        <p>
            I am a Canadian programmer that loves to dig into libraries. I
            specialize myself in game development, and back-end web development.
            I enjoy creating libraries and tools that can be used by other
            developers. I try my best to keep my work both efficient and
            organized.
        </p>
    </section>
    <section>
        <h2>Skills</h2>
        <p>
            You can see all the tools, languages and frameworks I use or once
            used.
        </p>
        <div id="skills-container">
            <div>
                <h3 title="All the languages I use">Languages</h3>
                <div class="skills">
                    <SkillIcon skill="csharp" />
                    <SkillIcon skill="cpp" />
                    <SkillIcon skill="ts" />
                    <SkillIcon skill="rust" />
                    <SkillIcon skill="java" />
                    <SkillIcon skill="js" />
                    <SkillIcon skill="python" />
                    <SkillIcon skill="lua" />
                    <SkillIcon skill="php" />
                </div>
            </div>

            <div>
                <h3 title="All the engines and frameworks I use">
                    Engines & Frameworks
                </h3>
                <div class="skills">
                    <SkillIcon skill="unity" />
                    <SkillIcon skill="unreal" />
                    <SkillIcon skill="nodejs" />
                    <SkillIcon skill="react" />
                    <SkillIcon skill="codeigniter" />
                    <SkillIcon skill="jquery" />
                </div>
            </div>

            <div>
                <h3 title="All the databases I use">Databases</h3>
                <div class="skills">
                    <SkillIcon skill="mysql" />
                    <SkillIcon skill="mongodb" />
                </div>
            </div>

            <div>
                <h3 title="All development tools I use">Dev Tools</h3>
                <div class="skills">
                    <SkillIcon skill="git" />
                    <SkillIcon skill="github" />
                    <SkillIcon skill="docker" />
                    <SkillIcon skill="swagger" />
                    <SkillIcon skill="sonarqube" />
                </div>
            </div>

            <div>
                <h3 title="All the scripting and markup languages I use">
                    Markup & Scripting
                </h3>
                <div class="skills">
                    <SkillIcon skill="bash" />
                    <SkillIcon skill="markdown" />
                    <SkillIcon skill="html" />
                    <SkillIcon skill="css" />
                </div>
            </div>

            <div>
                <h3 title="All operating systems I use">Operating Systems</h3>
                <div class="skills">
                    <SkillIcon skill="linux" />
                    <SkillIcon skill="windows" />
                </div>
            </div>

            <div>
                <h3 title="All collaboration tools I use">
                    Collaboration Tools
                </h3>
                <div class="skills">
                    <SkillIcon skill="jira" />
                    <SkillIcon skill="slack" />
                </div>
            </div>
        </div>
    </section>
</article>

<style>
    #skills-container {
        display: flex;
        flex-wrap: wrap;
        gap: 10px;
        justify-content: space-evenly;
    }

    #skills-container > div {
        box-sizing: border-box;
        flex: fit-content;
        overflow-x: hidden;
    }

    .skills {
        display: flex;
        gap: 1rem;
        justify-content: space-evenly;
        flex-wrap: wrap;

        padding: 1rem;
        border-radius: 5px;

        background-color: var(--background-input);

        border: 1px solid var(--border-container);

        user-select: none;
        overflow: hidden;
    }
</style>
