<template>
  <q-page class="sin-padding-margin">
    <section class="q-pa-md">
      <q-card
        class="col-12 q-pa-md my-font-regular row"
        style="box-shadow: 0px 0px 5px 0px #0000004d; position: relative"
      >
        <q-btn
          @click="copyToClipboard()"
          icon="content_copy"
          flat
          round
          dense
          color="secondary"
          style="position: absolute; top: 10px; right: 10px;"
        />

        <span class="col-12 text-bold">DATOS DE ENVÍO</span> <br><br>

        <span class="col-12">
          <strong>Name:</strong>
          {{ form.codname }}
        </span>

        <span class="col-12">
          <strong>Last name:</strong>
          VZLACARGO
        </span>

        <span class="col-12">
          <strong>Address:</strong>
          11017 NW 122ND ST #17
        </span>

        <span class="col-12">
          <strong>City:</strong>
          MEDLEY
        </span>

        <span class="col-12">
          <strong>State:</strong>
          FLORIDA
        </span>

        <span class="col-12">
          <strong>Zip code:</strong>
          33178
        </span>
      </q-card>
    </section>
  </q-page>
</template>

<script>
import { mapGetters } from 'vuex'

export default {
  name: 'DatosEnvioPage',
  data () {
    return {
      form: {
        codname: ''
      }
    }
  },
  mounted () {
    this.getUserInfo()
  },
  methods: {
    ...mapGetters('generals', ['UserInfo']),
    async getUserInfo () {
      this.$q.loading.show()
      const userInfo = this.UserInfo()
      const { result } = await this.$api.get('edit-user/client?usuario_id=' + userInfo.user.usuario_id)
      this.$q.loading.hide()

      if (result) {
        this.form.codname = result.nombres + result.cod_usuario
      }
    },
    copyToClipboard () {
      let content = `Name: ${this.form.codname}\n`
      content += 'Last name: VZLACARGO\n'
      content += 'Address: 11017 NW 122ND ST #17\n'
      content += 'City: MEDLEY\n'
      content += 'State: FLORIDA\n'
      content += 'Zip code: 33178\n'

      const el = document.createElement('textarea')
      el.value = content
      document.body.appendChild(el)
      el.select()
      try {
        document.execCommand('copy')
        this.$q.notify({
          message: 'La información ha sido copiada con éxito',
          color: 'positive'
        })
      } catch (err) {
        this.$q.notify('Failed to copy shipping details')
        console.log('Something went wrong', err)
      }
      document.body.removeChild(el)
    }
  }
}
</script>
