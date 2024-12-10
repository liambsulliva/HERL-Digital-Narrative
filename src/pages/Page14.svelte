<script lang="ts">
  import Description from "../lib/Description.svelte";
  import Picture from "../lib/Picture.svelte";
  import "../styles/pageStyles.css";
</script>

<!-- Main container for Page 13 content -->
<div class="timeline-container">
  <!-- 2005 -->
  <section class="year-section">
    <h2 class="year-title">2005</h2>
    <div class="milestone-item">
      <h3 class="milestone-title">
        OASCF (OBLIQUE SUSPENSION CASTER FORK) PATENT
      </h3>
      <Picture
        width="w-[25rem]"
        src="./images/oascfdiagram.jpeg"
        alt="The OASCF Patent Diagram."
      />
      <div class="milestone-description">
        <Description
          content="A patent was awarded for this innovative wheelchair design, focusing on effective shock absorption for both horizontal and vertical impacts during travel over uneven terrain."
        />
      </div>
    </div>
  </section>
</div>
