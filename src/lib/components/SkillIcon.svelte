<script lang="ts">
    interface Props {
        skill: string;
    }

    interface Skill {
        iconClass: string;
        text: string;
    }

    const UNKNOWN_SKILL: Skill = {
        iconClass: "devicon-unknown",
        text: "???",
    };

    const SKILLS: Map<String, Skill> = new Map([
        ["csharp", { iconClass: "devicon-csharp-plain", text: "C#" }],
        ["cpp", { iconClass: "devicon-cplusplus-plain", text: "C++" }],
        [
            "ts",
            {
                iconClass: "devicon-typescript-plain",
                text: "TypeScript",
            },
        ],
        ["js", { iconClass: "devicon-javascript-plain", text: "JavaScript" }],
        ["java", { iconClass: "devicon-java-plain", text: "Java" }],
        ["rust", { iconClass: "devicon-rust-plain", text: "Rust" }],
        ["php", { iconClass: "devicon-php-plain", text: "PHP" }],
        ["lua", { iconClass: "devicon-lua-plain", text: "Lua" }],
        ["html", { iconClass: "devicon-html5-plain", text: "HTML" }],
        ["css", { iconClass: "devicon-css3-plain", text: "CSS" }],
        ["python", { iconClass: "devicon-python-plain", text: "Python" }],
        ["svelte", { iconClass: "devicon-svelte-plain", text: "Svelte" }],
        ["bash", { iconClass: "devicon-bash-plain", text: "Bash" }],
        [
            "markdown",
            {
                iconClass: "devicon-markdown-plain",
                text: "Markdown",
            },
        ],
        [
            "nodejs",
            {
                iconClass: "devicon-nodejs-plain",
                text: "NodeJS",
            },
        ],
        [
            "jquery",
            {
                iconClass: "devicon-jquery-plain",
                text: "JQuery",
            },
        ],
        [
            "react",
            {
                iconClass: "devicon-react-plain",
                text: "React",
            },
        ],
        [
            "codeigniter",
            {
                iconClass: "devicon-codeigniter-plain",
                text: "CodeIgniter",
            },
        ],
        [
            "mysql",
            {
                iconClass: "devicon-mysql-plain",
                text: "MySQL",
            },
        ],
        [
            "mongodb",
            {
                iconClass: "devicon-mongodb-plain",
                text: "MongoDB",
            },
        ],
        [
            "github",
            {
                iconClass: "devicon-github-plain",
                text: "GitHub",
            },
        ],
        ["git", { iconClass: "devicon-git-plain", text: "Git" }],
        [
            "windows",
            {
                iconClass: "devicon-windows11-plain",
                text: "Windows",
            },
        ],
        ["linux", { iconClass: "devicon-linux-plain", text: "Linux" }],
        ["docker", { iconClass: "devicon-docker-plain", text: "Docker" }],
        [
            "sonarqube",
            {
                iconClass: "devicon-sonarqube-plain",
                text: "SonarQube",
            },
        ],
        [
            "swagger",
            {
                iconClass: "devicon-swagger-plain",
                text: "Swagger",
            },
        ],
        ["jira", { iconClass: "devicon-jira-plain", text: "Jira" }],
        ["slack", { iconClass: "devicon-slack-plain", text: "Slack" }],
        [
            "unity",
            {
                iconClass: "devicon-unity-plain",
                text: "Unity",
            },
        ],
        [
            "unreal",
            {
                iconClass: "devicon-unrealengine-plain",
                text: "Unreal Engine",
            },
        ],
        ["godot", { iconClass: "devicon-godot-plain", text: "Godot" }],
        ["github-actions", { iconClass: "devicon-githubactions-plain", text: "GitHub Actions" }],
    ]);

    const { skill }: Props = $props();
    // svelte-ignore state_referenced_locally
    const skillData = SKILLS.get(skill) ?? UNKNOWN_SKILL;
</script>

{#if skillData != null}
    <div class="skill">
        <i class={skillData.iconClass}></i>
        <span>{skillData.text}</span>
    </div>
{/if}

<style>
    @import url("https://cdn.jsdelivr.net/gh/devicons/devicon@latest/devicon.min.css");

    .skill {
        position: relative;
    }

    .skill i {
        display: block;
        color: var(--text-secondary);
        transition:
            color var(--transition-delay),
            transform var(--transition-delay);

        font-size: 4em;
    }

    .skill:hover i {
        color: var(--text-body);
        transform: translateY(-16px) scale(0.85);
    }

    .skill span {
        position: absolute;
        left: 0;
        right: 0;
        bottom: -0.5rem;

        user-select: none;
        white-space: nowrap;

        display: inline-flex;
        justify-content: center;
        text-align: center;

        opacity: 0;
        transform: translateY(16px);
        transition:
            opacity var(--transition-delay),
            transform var(--transition-delay);
    }

    .skill:hover span {
        opacity: 1;
        transform: translateY(0);
    }

    .devicon-unknown:before {
        content: "?";
    }
</style>
