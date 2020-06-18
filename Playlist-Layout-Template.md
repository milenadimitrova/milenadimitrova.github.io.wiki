<template>
  <div class="card border-0">
    <div class="card-body">
      <h4 class="card-title m-0 text-center">Your Playlists</h4>
    </div>
    <form class="formgroup m-3">
      <div class="input-group">
        <input
          type="text"
          class="form-control"
          name="Title"
          placeholder="Add a playlist"
          aria-describedby="buttonAdd"
          v-model="Title"
          ref="Title"
        />
        <div class="input-group-append">
          <button
            type="submit"
            class="btn btn-sm btn-info"
            id="buttonAdd"
            @click.prevent="handleAddPlaylist"
          >+</button>
        </div>
      </div>
    </form>
  </div>
</template>