<template>
  <!-- fortfolio herosecton -->
  <div class="bg-dark text-light py-5">
    <div class="container">
      <div class="row">
        <div class="col-6">
          <div class="card">
            <img src="../assets/man.jpg" class="card-img-top" alt="..." />
          </div>
        </div>
        <div class="col-6 d-flex flex-column justify-content-center">
          <h1 class="display-1">Hello, world!</h1>
          <p class="lead">
            This is a simple hero unit, a simple jumbotron-style component for calling extra
            attention to featured content or information.
          </p>
          <hr class="my-4" />
          <p>
            It uses utility classes for typography and spacing to space content out within the
            larger container.
          </p>
          <a class="btn btn-primary btn-lg" href="#" role="button">Learn more</a>
        </div>
      </div>
    </div>
  </div>
  <div></div>
</template>

<script setup lang="ts">
defineOptions({
  name: 'HeroSection',
})
</script>

<style scoped>
h1,
p,
a {
  transform: translateX(0px);
  animation: name 2s ease alternate;
}
.card {
  transform: translateX(0px);
  animation: card 2s ease alternate;
}
img {
  max-width: 100%;
  height: auto; /* maintain aspect ratio */
  display: block; /* remove inline gap */
}
@keyframes name {
  0% {
    transform: translateX(100px);
    opacity: 0;
  }
  100% {
    transform: translateX(0px);
    opacity: 1;
  }
}

@keyframes card {
  0% {
    transform: translateX(-100px);
    opacity: 0;
  }
  100% {
    transform: translateX(0px);
    opacity: 1;
  }
}
</style>
