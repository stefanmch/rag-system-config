<script lang="ts">
  const steps = [
    {
      label: 'Authentifizierung',
      icon: '🔐',
      description: 'Nutzer-Login und Verifizierung'
    },
    {
      label: 'Dokumenten-Upload',
      icon: '📄',
      description: 'Hochladen der Wissensbasis'
    },
    {
      label: 'Vorverarbeitung',
      icon: '⚙️',
      description: 'Dokumentenverarbeitung und Chunking'
    },
    {
      label: 'Embedding-Konfiguration',
      icon: '🧬',
      description: 'Auswahl und Einstellung des Embedding-Modells'
    },
    {
      label: 'Retriever-Setup',
      icon: '🔍',
      description: 'Konfiguration der Suchstrategie'
    },
    {
      label: 'LLM-Integration',
      icon: '🤖',
      description: 'Auswahl und Einstellung des Sprachmodells'
    },
    {
      label: 'Test & Optimierung',
      icon: '🎯',
      description: 'Testen und Feinabstimmung des Systems'
    }
  ];
</script>

<main>
  <h1>RAG-System Konfiguration</h1>
  <div class="pipeline">
    {#each steps as step, i}
      <div class="step">
        <div class="icon-container">
          <span class="icon">{step.icon}</span>
          {#if i < steps.length - 1}
            <div class="connector"></div>
          {/if}
        </div>
        <div class="label">{step.label}</div>
        <div class="description">{step.description}</div>
      </div>
    {/each}
  </div>
</main>

<style>
  main {
    max-width: 1200px;
    margin: 0 auto;
    padding: 2rem;
  }

  h1 {
    text-align: center;
    margin-bottom: 3rem;
    color: #2d3748;
  }

  .pipeline {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 1rem;
  }

  .step {
    flex: 1;
    min-width: 150px;
    text-align: center;
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
  }

  .icon-container {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    width: 100%;
  }

  .icon {
    background: #fff;
    border: 2px solid #4299e1;
    border-radius: 50%;
    width: 3rem;
    height: 3rem;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    position: relative;
    z-index: 2;
  }

  .connector {
    position: absolute;
    top: 50%;
    left: calc(50% + 1.5rem);
    right: calc(-50% + 1.5rem);
    height: 2px;
    background: #4299e1;
    z-index: 1;
  }

  .label {
    font-weight: 600;
    color: #2d3748;
    margin-top: 0.5rem;
  }

  .description {
    font-size: 0.875rem;
    color: #718096;
    max-width: 200px;
    margin: 0 auto;
  }

  @media (max-width: 768px) {
    .pipeline {
      flex-direction: column;
      align-items: center;
    }

    .connector {
      left: 50%;
      top: calc(100% + 0.5rem);
      width: 2px;
      height: 1rem;
      transform: translateX(-50%);
    }
  }
</style>
